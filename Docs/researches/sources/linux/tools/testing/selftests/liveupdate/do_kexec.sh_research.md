# Research: sources/linux/tools/testing/selftests/liveupdate/do_kexec.sh

## Purpose
Helper script to kexec into a kernel image with optional initramfs, reusing the current kernel command line.

## Important APIs/Data Structures
Uses environment variables `KERNEL` and `INITRAMFS`, defaults `/boot/bzImage` and `/boot/initramfs`, and `kexec` arguments `-l -s --reuse-cmdline` plus optional `--initrd`.

## Control Flow
With `set -e`, the script builds the `kexec` load command, appends initrd if the file exists, loads the kernel, then executes `kexec -e`.

## Dependencies
Depends on the `kexec` userspace tool, suitable privileges, and valid kernel/initramfs files.

## Integration Points
Registered as a `TEST_FILES` artifact by the liveupdate Makefile and used by liveupdate workflows needing reboot into another kernel.

## Risks
This is disruptive by design: successful `kexec -e` replaces the running kernel. Wrong paths or insufficient privilege abort because `set -e` is active.

## Test/Build Signals
Script success proceeds to kexec execution; nonzero exit before that indicates load/configuration failure.
