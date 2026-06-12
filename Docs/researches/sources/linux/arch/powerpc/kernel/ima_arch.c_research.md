# Research: sources/linux/arch/powerpc/kernel/ima_arch.c

## Purpose
This file supplies PowerPC-specific Integrity Measurement Architecture policy defaults based on secure boot and trusted boot state. It selects which built-in IMA rules should be enabled for kexec images and kernel modules.

## Important APIs/data structures
- Static policy tables: `secure_rules`, `trusted_rules`, `secure_and_trusted_rules`.
- Public selector: `arch_get_ima_policy`.
- Boot-state helpers used: `is_ppc_secureboot_enabled`, `is_ppc_trustedboot_enabled`, `set_module_sig_enforced`.

## Control flow
- `arch_get_ima_policy` checks secure boot first.
- On secure boot systems, it forces module signature enforcement and returns either secure-only or secure+trusted rules depending on trusted boot state.
- On non-secure but trusted boot systems, it returns the measurement-only `trusted_rules`.
- If neither boot mode is active, it returns `NULL`, meaning no architecture-specific IMA policy additions.

## Dependencies
- IMA core definitions from `linux/ima.h`.
- Platform boot-state helpers from `asm/secure_boot.h`.
- Optional interaction with `CONFIG_MODULE_SIG` to avoid duplicate module appraisal rules.

## Integration points
- Called by IMA core to fetch architecture policy additions.
- Couples PowerPC firmware boot-state reporting with the kernel’s integrity policy.

## Risks
- Policy choice is entirely dependent on boot-state helpers being correct.
- The module appraisal rule changes depending on `CONFIG_MODULE_SIG`, so integration assumptions between module signing and IMA matter.
- The file is simple, but a wrong rule string would directly alter security posture.

## Test/build signals
- Main build variation is `CONFIG_MODULE_SIG`.
- Runtime validation is observing the expected IMA policy additions under secure boot, trusted boot, both, or neither.
- No local tests are defined.
