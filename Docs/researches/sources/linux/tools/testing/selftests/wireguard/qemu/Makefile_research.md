# Research: sources/linux/tools/testing/selftests/wireguard/qemu/Makefile

## Purpose
This Makefile builds and runs the WireGuard QEMU test environment across many architectures, including cross toolchain setup, kernel build configuration, initramfs composition, and QEMU launch.

## Important APIs/Data Structures
Important variables include `ARCH`, `CBUILD`, `CHOST`, `QEMU_ARCH`, `KERNEL_ARCH`, `KERNEL_BZIMAGE`, `KERNEL_BUILD_PATH`, `TOOLCHAIN_PATH`, `USERSPACE_DEPS`, `QEMU_MACHINE`, and `QEMU_VPORT_RESULT`. It defines download macros for tarballs and files, architecture-specific QEMU/kernel settings, and targets such as `qemu`, `build`, `clean`, `distclean`, `cacheclean`, and `menuconfig`.

## Control Flow
The Makefile infers or accepts an architecture, selects cross-compiler and QEMU settings, downloads/install toolchains and kernel headers as needed, builds the kernel image, builds userspace test artifacts, constructs a minimal root filesystem, then launches QEMU with virtio serial result reporting.

## Dependencies
It depends on GNU make, QEMU, cross musl toolchains downloaded from WireGuard infrastructure, kernel sources/config fragments, ccache when present, and network access for cache misses.

## Integration Points
It integrates the WireGuard namespace test environment with kernel builds and the companion `init.c` process used inside the guest.

## Risks
The file is highly architecture-sensitive. Download availability, host KVM support, QEMU machine compatibility, and stale build caches can all affect results.

## Test/Build Signals
Successful `build` produces the architecture-specific kernel image; successful `qemu` boots the guest and returns results through the configured virtio serial port. Clean targets remove build and cache artifacts at different scopes.
