# Research: sources/linux/arch/x86/include/asm/gsseg.h

## Purpose
Declares GS-segment related assembly helpers and encodings, including support for the LKGS instruction sequence and GS selector loading.

## Important APIs/Data Structures
- Exported or inline routines: `asm_load_gs_index`
- Important macros/constants: `_ASM_X86_GSSEG_H`, `LKGS_DI`

## Control Flow
Mostly macro and declaration level: code emits the named instruction bytes or calls the GS-index loader helper when direct segment changes are required.

## Dependencies
- Direct includes: `<linux/types.h>`, `<asm/asm.h>`, `<asm/cpufeature.h>`, `<asm/alternative.h>`, `<asm/processor.h>`, `<asm/nops.h>`.
- Build signal from the file itself: approximately 66 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by low-level entry, percpu, and segment-management code that needs explicit GS manipulation on x86.

## Risks
Segment-register manipulation is privileged, fragile state. Bad selector or base handling breaks percpu addressing and entry code invariants.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
