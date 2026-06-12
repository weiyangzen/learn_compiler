# Research: sources/linux/security/ipe/Makefile
## Purpose
This Makefile builds the IPE LSM objects and generates an optional compiled-in boot policy source.

## Important APIs/Data Structures
- `quiet_cmd_polgen` and `cmd_polgen` invoke `scripts/ipe/polgen/polgen` to create `security/ipe/boot_policy.c` from `CONFIG_IPE_BOOT_POLICY`.
- `obj-$(CONFIG_SECURITY_IPE)` lists the core IPE objects.
- `obj-$(CONFIG_SECURITY_IPE_KUNIT_TEST)` adds parser KUnit tests.

## Control Flow
When IPE is enabled, the generated `boot_policy.o` and all core source files are linked. The generated source is rebuilt when the polgen tool or configured boot policy changes.

## Dependencies
The Makefile depends on the kernel build system, the polgen script, and Kconfig symbols from `Kconfig`.

## Integration Points
`ipe.c` references `ipe_boot_policy`, which is supplied by generated `boot_policy.c`. Parser tests are linked only when KUnit testing is configured.

## Risks
A stale or missing generated boot policy source can break IPE initialization. The boot policy command takes a configured path, so path validity and build reproducibility matter.

## Test/Build Signals
Signals include successful builds with empty and non-empty `CONFIG_IPE_BOOT_POLICY`, generated `boot_policy.c` cleanup through `clean-files`, and KUnit object inclusion when `SECURITY_IPE_KUNIT_TEST=y`.
