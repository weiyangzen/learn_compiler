# Research: sources/linux/tools/testing/selftests/kexec/test_kexec_file_load.sh

## Purpose

`test_kexec_file_load.sh` verifies expected `kexec_file_load` behavior under secure boot, PE signature requirements, IMA appraisal requirements, xattr IMA signatures, and appended module signatures.

## Important APIs and Data Structures

- Sources `kexec_common_lib.sh` for logging, root checks, kernel config, secure boot, and IMA policy helpers.
- `is_ima_sig_required()` checks persistent and runtime IMA policy requirements for kexec kernel signatures.
- `check_for_pesig()`, `check_for_imasig()`, and `check_for_modsig()` inspect the boot kernel image for PE, IMA xattr, and appended signatures.
- `kexec_file_load_test()` invokes `kexec --load --kexec-file-syscall` and interprets success/failure against the expected policy matrix.

## Control Flow

The script requires root, obtains kernel config, skips if `CONFIG_KEXEC_FILE` is absent, records relevant IMA/kexec/keyring options, determines secure boot state, detects available signatures, then attempts `kexec_file_load`. Success is only accepted when required signatures are present; failure is accepted when it matches missing keys or missing required signatures.

## Dependencies

It depends on `kexec`, root privileges, kernel config access, `/boot/vmlinuz-$(uname -r)`, `pesign`, `getfattr`, `tail`, securityfs/IMA policy access, and the common kexec shell library.

## Integration Points

The kexec Makefile registers this as a kselftest script on x86 and ppc64le and installs `kexec_common_lib.sh` next to it. It uses common pass/fail/skip exits.

## Risks

The policy matrix is complex and can be affected by custom IMA policy, platform keyring configuration, boot image location, and tool availability. Some missing-signature cases are necessarily classified as "possibly" missing IMA signatures when runtime policy cannot be read.

## Test and Build Signals

Runtime signals are skip for missing prerequisites/config/tooling, pass when `kexec_file_load` success/failure matches the active signature policy, and fail when loading succeeds without required signatures or fails contrary to detected policy.
