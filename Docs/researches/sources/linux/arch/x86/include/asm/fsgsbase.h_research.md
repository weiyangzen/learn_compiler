# Research: sources/linux/arch/x86/include/asm/fsgsbase.h

## Purpose
Declares task- and CPU-facing helpers for reading and writing FS/GS base, and provides inline wrappers around the `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` instructions when available.

## Important APIs/Data Structures
- Exported or inline routines: `x86_fsbase_read_task`, `x86_gsbase_read_task`, `x86_fsbase_write_task`, `x86_gsbase_write_task`, `x86_gsbase_read_cpu_inactive`, `x86_gsbase_write_cpu_inactive`
- Important macros/constants: `_ASM_FSGSBASE_H`

## Control Flow
Callers either operate on task state through exported helpers or directly read/write current CPU base registers through the inline instruction wrappers.

## Dependencies
- Direct includes: `<asm/msr.h>`, `<asm/cpufeature.h>`.
- Build signal from the file itself: approximately 85 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by context-switch, TLS handling, per-CPU GS base management, and any code that needs direct base-register access without going through MSRs.

## Risks
FS/GS base mistakes cross privilege and TLS boundaries. Wrong use can corrupt thread-local storage, per-CPU addressing, or inactive-CPU state tracking.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
