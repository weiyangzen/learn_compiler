# Research: sources/llvm-project/lldb/scripts/lldb-test-qemu/run-qemu.sh

## Purpose
This shell script starts QEMU system-mode emulation for ARM or AArch64 LLDB testing using a kernel image and root filesystem image. It includes optional AArch64 CPU feature toggles for SVE, MTE, and SME.

## Important APIs/data structures
The main function is `run_qemu`, which assembles and executes the `qemu-system-*` command. Important variables include `ARCH`, `ROOTFS_IMG`, `KERNEL_IMG`, `QEMU_BIN`, `QEMU_MACHINE`, `QEMU_CPU`, and feature flags `SVE`, `MTE`, `SME`.

## Control flow
The script parses command-line options, validates image/kernel/QEMU paths or derives defaults from `linux.build/<arch>` and `qemu.git/*-softmmu`, selects machine and CPU arguments based on architecture and feature flags, then calls `run_qemu`. QEMU is launched with virtio block/network devices, a tap network backend, serial console via `-nographic`, and a Linux command line pointing root to `/dev/vda`.

## Dependencies
It depends on Bash, QEMU system emulators for ARM/AArch64, Linux kernel images built for the target architecture, a rootfs image, tap networking setup, and a host environment able to run QEMU.

## Integration points
It consumes rootfs images from `rootfs.sh` and default QEMU/kernel outputs from `setup.sh`. It is part of LLDB's manual QEMU-based testing workflow for ARM targets.

## Risks
The architecture validation condition uses `&&` where rejecting non-ARM values would normally use `&&` against inequality or `||` against equality checks, so invalid architectures can slip through until later path checks. Tap networking may require host setup outside the script. Feature flags are meaningful only for AArch64 and depend on QEMU CPU support.

## Test/build signals
Success is a QEMU boot reaching a console with the provided rootfs. Failures usually appear as missing image/binary messages, kernel boot failure, unsupported CPU feature options, or network/tap errors.
