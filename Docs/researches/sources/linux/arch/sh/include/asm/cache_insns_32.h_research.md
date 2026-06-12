# Research: sources/linux/arch/sh/include/asm/cache_insns_32.h

## Purpose
Encodes SH cache-operation opcodes and address-formatting constants used by low-level cache maintenance code on 32-bit parts.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_CACHE_INSNS_32_H`, `__icbi(addr)`, `__ocbp(addr)`, `__ocbi(addr)`, `__ocbwb(addr)`.
- Direct include dependencies visible in the file are `<linux/types.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<linux/types.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SH4A`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Cache maintenance mistakes can leave stale instructions or dirty data visible to other mappings, which usually shows up as sporadic faults or silent corruption.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_CACHE_INSNS_32_H`, `__icbi(addr)`, `__ocbp(addr)`, `__ocbi(addr)`, `__ocbwb(addr)` without falling back to generic definitions.
- File shape signal: this header is 22 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
