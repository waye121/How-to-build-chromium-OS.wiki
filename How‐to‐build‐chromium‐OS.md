Welcome to the How-to-build-chromium-OS wiki!

# 0. Development Environment Setup
My development environment:
Terminal: MacBook Air M2 (Arm64) 16GB/1TB,
Build server: Ubuntu 22.04 Arm 64 running on Parallels Desktop 17 for Mac,

In China, scientific internet access is required to access Google and related organization's code. My personal device is already capable of scientific internet access, so I will skip this step.
I use a VPN client: Surge Terminal, VPN provider: VPNSO.

During the development process, I encountered that rcos_sdk does not support the arm64 environment, so I replaced the build server with:
AMD Ryzen 3990X (X64) 64GB/200GB

Since the server does not have scientific internet access, it needs to be set up.
On this server, I use the VPN client: OpenVPN, VPN provider: StrongVPN.

# 1. Create a Compilation Environment.
The compilation toolset is depot_tools, and you can refer to the following configuration to set it up,
* https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up

* During the creation process, the following error may occur:
`File "/home/ubuntu/chromiumos/.repo/repo/main.py", line 81
file=sys.stderr,
^
SyntaxError: invalid syntax`
The reason for the error is that the Python version and the repo version do not match.
It should be noted that repo must be manually configured with a version, and ensure that the Python version is greater than 3.6.

# 2. Download Chromium OS Code:
Refer to the following: 
* https://www.chromium.org/chromium-os/quick-start-guide/
Only the "Get the full code" section is needed.

# 3. Start Compilation:
After setting up the environment variables for depot_tools, you can run the rcos_sdk command in the Chromium OS code directory.
Running rcos_sdk will generate the chroot directory in the root directory and will take a long time to complete the SDK environment setup.
When the SDK environment deployment is complete, running rcos_sdk again will enter the configuration and compilation mode:

## 3.1 Setting:
* export BOARD=amd64-generic
* cros build-packages --board=${BOARD}
## 3.2 Start compilation:
* cros build-image --board=${BOARD}

# As of now, the compilation on the server has not been completed, and the remaining tasks are pending completion.
Pending Tasks:
========================================================

1. Download the release-R114-15437.B branch and complete the compilation.
2. Configure kvm-qemu and run Chromium OS on the emulator.
3. Replace the Chromium OS kernel with version 5.15.111, recompile it, and ensure successful execution. Resolve any issues during startup.
4. Create a dev server for debugging Chromium OS.
5. Upgrade the local Chromium OS via the dev server.