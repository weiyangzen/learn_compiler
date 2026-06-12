# Research: sources/linux/tools/testing/selftests/kho/init.c

## Purpose

`init.c` is the minimal static init program embedded in the Kexec Handover selftest initrd. It mounts required filesystems, reloads the bundled kernel through `kexec_file_load`, and reboots into it to test KHO restore.

## Important APIs and Data Structures

- `COMMAND_LINE_SIZE` mirrors the architecture command-line buffer size.
- `KERNEL_IMAGE` is `/kernel`, the kernel file placed into the initrd by `vmtest.sh`.
- `mount_filesystems()` mounts debugfs at `/debugfs` and proc at `/proc`.
- `kexec_file_load()` wraps `syscall(__NR_kexec_file_load, ...)`.
- `kexec_load()` reads `/proc/cmdline`, opens `/kernel`, and loads it with `KEXEC_FILE_NO_INITRAMFS`.

## Control Flow

`main()` mounts debugfs and proc, loads the bundled kernel using the current command line, then calls `reboot(RB_KEXEC)`. If any step fails it falls back to `reboot(RB_AUTOBOOT)` and exits with failure.

## Dependencies

It depends on Linux nolibc/static-build compatibility from the wrapper, procfs, debugfs, the kexec file-load syscall, a kernel image at `/kernel`, and reboot/kexec permissions inside the test VM.

## Integration Points

`vmtest.sh` compiles this file into a static `/init`, packs it into the generated initrd with `/kernel`, and boots QEMU into that initrd. The KHO kernel test validates restore after this init performs the kexec handoff.

## Risks

The command-line read assumes a trailing newline and writes `cmdline[len - 1] = 0`; unusual `/proc/cmdline` reads need care. The program has minimal diagnostics because it runs as init in a test VM. Mount/load failures trigger reboot rather than detailed reporting.

## Test and Build Signals

Build signal is successful static compilation by `vmtest.sh` using installed kernel headers and nolibc includes. Runtime signal is that the VM reaches a second kernel boot and emits the KHO success string consumed by the wrapper.
