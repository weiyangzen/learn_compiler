# Research: sources/linux/tools/testing/selftests/bpf/vmtest.sh

## Purpose
`vmtest.sh` builds a kernel and BPF selftests, prepares a root filesystem image, runs the tests under QEMU, and copies logs back to a host output directory. It is a convenience runner for BPF CI-like VM execution across supported architectures.

## Important APIs/data structures
- Architecture case block defines `QEMU_BINARY`, console, host/cross QEMU flags, boot image path, and `ARCH` for `s390x`, `x86_64`, `aarch64`, `riscv64`, and `ppc64el`.
- Key variables include `DEFAULT_COMMAND`, `OUTPUT_DIR`, `ROOTFS_IMAGE`, `KCONFIG_REL_PATHS`, `LOG_FILE`, `EXIT_STATUS_FILE`, and compile job count.
- Functions cover rootfs download/load, image mount/unmount, kernel config update, kernel/selftest rebuild, init script injection, QEMU launch, log copying, and error trapping.

## Control flow
`main` resolves the kernel checkout, parses options (`-l`, `-i`, `-d`, `-j`, `-s`, `-h`), validates cross-compile requirements, updates a cached Kconfig from BPF config fragments, rebuilds the kernel, creates or refreshes the rootfs image as needed, builds BPF selftests, writes an init script that runs the requested command in `/root/bpf`, launches QEMU, then mounts the image again to retrieve logs and exit status.

## Dependencies
The script depends on Bash, QEMU for the target architecture, kernel build tooling, root privileges for loopback mounting and rootfs manipulation, ext4 tools, `sudo`, `realpath`, and BPF selftest config fragments. It also depends on an available rootfs source or local image.

## Integration points
It is tied to `tools/testing/selftests/bpf` and the kernel source tree layout. It integrates host builds, BPF selftest installation into the VM image, QEMU boot arguments, and kselftest command execution.

## Risks
- Requires privileged host operations and can fail in restricted CI containers.
- Architecture support is explicit; unsupported `PLATFORM` values exit early.
- Cached rootfs/config state can become stale if external dependencies change without timestamp updates.
- The injected command is shell text, so quoting matters for complex commands.

## Test/build signals
Signals include successful kernel image creation at the architecture-specific path, successful BPF selftest build, QEMU boot to the generated init script, `Logs saved in $OUTPUT_DIR/$LOG_FILE`, and an exit code copied from the VM's `exit_status` file.
