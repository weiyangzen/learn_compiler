# Research: sources/linux/tools/testing/selftests/kexec/kexec_common_lib.sh

## Purpose

`kexec_common_lib.sh` provides shared shell helpers for kexec selftests, including kselftest-style logging, root checks, secure boot detection, kernel config discovery, securityfs mounting, and IMA policy lookup.

## Important APIs and Data Structures

- Global defaults: `VERBOSE`, `IKCONFIG`, `KERNEL_IMAGE`, and `SECURITYFS`.
- Result helpers: `log_info()`, `log_pass()`, `log_fail()`, and `log_skip()`.
- Environment probes: `get_efivarfs_secureboot_mode()`, `get_ppc64_secureboot_mode()`, `get_arch()`, `get_secureboot_mode()`, `require_root_privileges()`, and `kconfig_enabled()`.
- Config/policy helpers: `get_kconfig()`, `mount_securityfs()`, and `check_ima_policy()`.

## Control Flow

Consumer scripts source this file, call `require_root_privileges()`, call `get_kconfig()`, then use `kconfig_enabled()` and secure-boot helpers to decide expected kexec behavior. `get_kconfig()` tries `/lib/modules/$(uname -r)/config`, `/proc/config.gz`, `modprobe configs`, and `scripts/extract-ikconfig` against the boot kernel or `configs.ko`. IMA policy checks mount securityfs if needed and grep policy rules.

## Dependencies

It depends on POSIX shell utilities, `grep`, `awk`, `find`, `hexdump`, `gunzip`, `modprobe`, `mount`, securityfs, efivarfs or powerpc secureboot device-tree files, kernel config availability, and the current boot image at `/boot/vmlinuz-$(uname -r)`.

## Integration Points

`test_kexec_load.sh`, `test_kexec_file_load.sh`, and `test_kexec_jump.sh` source this library. Its exit codes implement kselftest pass/fail/skip semantics for all those scripts.

## Risks

The script uses non-POSIX `==` tests in some paths despite `/bin/sh`, so shell implementation matters. Secure boot and IMA policy detection are inherently platform-specific. `get_kconfig()` writes a temporary config path and may skip if extraction tooling is unavailable.

## Test and Build Signals

Runtime signals are accurate skip/pass/fail exits from consumers, correct kernel config discovery, correct secureboot mode reporting, and successful IMA policy lookup when the tests need it.
