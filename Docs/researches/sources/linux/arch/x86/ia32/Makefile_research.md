# Research: sources/linux/arch/x86/ia32/Makefile

## Purpose
This Makefile controls whether the IA32 audit compatibility object is built as part of the x86 32-bit emulation subsystem.

## Important APIs/Data Structures
- `audit-class-$(CONFIG_AUDIT) := audit.o` makes the audit object conditional on kernel auditing support.
- `obj-$(CONFIG_IA32_EMULATION) += $(audit-class-y)` ties the result to IA32 emulation support.

## Control Flow
- `audit.o` is only added when both IA32 emulation and auditing are enabled through the two-level variable expansion.

## Dependencies
- Depends on `CONFIG_IA32_EMULATION` and `CONFIG_AUDIT`.

## Integration Points
- Controls inclusion of `arch/x86/ia32/audit.c` into the compat syscall audit path.

## Risks
- None in logic, but missing one of the config symbols means the IA32 audit classifier is absent by design.

## Test/Build Signals
- Build coverage across audit-enabled and audit-disabled IA32 emulation configs is sufficient here.
