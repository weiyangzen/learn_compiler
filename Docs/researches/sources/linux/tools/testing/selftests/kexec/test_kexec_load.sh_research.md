# Research: sources/linux/tools/testing/selftests/kexec/test_kexec_load.sh

## Purpose

`test_kexec_load.sh` checks whether the older `kexec_load` syscall is blocked when secure boot and IMA architecture policy require signed kernel loading.

## Important APIs and Data Structures

- Sources `kexec_common_lib.sh`.
- Checks `CONFIG_KEXEC`, `CONFIG_IMA_APPRAISE`, and `CONFIG_IMA_ARCH_POLICY`.
- Uses `get_secureboot_mode()` for platform secure boot state.
- Invokes `kexec --load $KERNEL_IMAGE` and `kexec --unload`.

## Control Flow

The script requires root, loads kernel config, skips if `CONFIG_KEXEC` is disabled, records IMA appraisal and architecture policy flags, checks secure boot, then attempts `kexec --load`. If the load succeeds under secure boot plus arch policy, the test fails; otherwise success or failure is classified according to whether the policy should block the syscall.

## Dependencies

It depends on root privileges, the `kexec` userspace tool, the common kexec shell library, kernel config access, secure boot detection, and the current kernel image path.

## Integration Points

The kexec Makefile registers this script for x86 and ppc64le selftest runs and installs `kexec_common_lib.sh` beside it.

## Risks

Expected behavior depends on platform secure boot and IMA configuration, so incorrect detection can invert pass/fail results. The test unloads a successful kexec image, but failures before unload handling could leave system kexec state changed.

## Test and Build Signals

Runtime signals are skip when prerequisites/config are absent, pass when `kexec_load` is accepted or rejected according to active policy, and fail when policy-required blocking is not enforced or an unexpected rejection occurs.
