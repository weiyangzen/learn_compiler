# Research: sources/linux/arch/x86/include/asm/init.h

## Purpose
Declares the descriptor used to build early identity mappings and the helpers that create or free those page tables.

## Important APIs/Data Structures
- Exported or inline routines: `kernel_ident_mapping_free`
- Key data structures: structs `x86_mapping_info`.
- Important macros/constants: `_ASM_X86_INIT_H`

## Control Flow
Callers fill `struct x86_mapping_info` with page-allocation hooks and flags, call `kernel_ident_mapping_init()` over the desired physical range, then free intermediate tables through `kernel_ident_mapping_free()` when the temporary mapping is no longer needed.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 20 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by early boot and decompression/setup code that needs architecture-controlled identity mappings while transitioning paging modes or bringing up the kernel map.

## Risks
Identity-mapping mistakes usually fail catastrophically at boot or during early paging transitions.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
