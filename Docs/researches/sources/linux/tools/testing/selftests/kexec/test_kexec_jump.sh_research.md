# Research: sources/linux/tools/testing/selftests/kexec/test_kexec_jump.sh

## Purpose

`test_kexec_jump.sh` is the kselftest wrapper for the x86_64 kexec jump helper. It skips incompatible policy/configuration states and reports pass/fail for `./test_kexec_jump`.

## Important APIs and Data Structures

- Sources `kexec_common_lib.sh`.
- Checks `CONFIG_KEXEC_JUMP`, `CONFIG_IMA_APPRAISE`, and `CONFIG_IMA_ARCH_POLICY`.
- Uses `get_secureboot_mode()` and common logging helpers.
- Runs the compiled `test_kexec_jump` binary.

## Control Flow

The script requires root, obtains kernel config, skips if kexec jump is disabled, reads IMA and architecture policy flags, detects secure boot, skips when secure boot plus IMA architecture policy are enabled, then invokes `./test_kexec_jump` and maps its exit status to kselftest pass/fail.

## Dependencies

It depends on root privileges, kernel config discovery, the common kexec library, `CONFIG_KEXEC_JUMP`, secure boot state, and the compiled helper binary.

## Integration Points

The Makefile registers this script only on 64-bit x86 and builds `test_kexec_jump` for it. The script shares the same logging/skip semantics as the other kexec selftests.

## Risks

If the helper fails badly the system may crash or reboot before the script can report failure. The script contains hard skip logic for secure boot plus IMA arch policy because unsigned kexec jump behavior is expected to be blocked there.

## Test and Build Signals

Runtime success is either a justified skip for missing config/policy constraints or a pass after `test_kexec_jump` exits zero. Nonzero helper status is reported as fail if control returns to the script.
