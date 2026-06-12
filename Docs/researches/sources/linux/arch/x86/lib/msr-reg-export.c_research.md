# Research: sources/linux/arch/x86/lib/msr-reg-export.c

## Purpose
Exports the register-array-based safe MSR access helpers so non-local code can call them.

## Important APIs/Data Structures
- Exports `rdmsr_safe_regs` and `wrmsr_safe_regs`.
- The underlying API shape is `int {rdmsr,wrmsr}_safe_regs(u32 gprs[8])`.

## Control Flow
- No executable logic; the file only emits export directives.

## Dependencies
- Includes `linux/export.h` and `asm/msr.h`.
- Depends on symbol definitions from `msr-reg.S`.

## Integration Points
- Makes the assembly MSR helper routines visible outside the local object file/link unit.

## Risks
- Export-only files hide dependency problems until link time if the backing symbols change name or ABI.

## Test/Build Signals
- Link success with `msr-reg.S` is the effective build validation.
