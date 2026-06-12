# Research: sources/linux/arch/sparc/include/asm/mmu_32.h

## Purpose
Provides the minimal SPARC32 MMU context type and exports the physical context-table pointer used by SRMMU code.

## Important APIs/Data Structures
- `typedef unsigned long mm_context_t`.
- `extern ctxd_t *srmmu_ctx_table_phys`.

## Control Flow
SPARC32 MM code uses `mm_context_t` as the opaque per-mm context value and accesses `srmmu_ctx_table_phys` from SRMMU implementation code.

## Dependencies
- Depends on `ctxd_t` from page/MMU-related headers included by consumers.

## Integration Points
SRMMU context allocation and low-level page-table code use this declaration.

## Risks
The header is intentionally small, so consumers must already include supporting typedefs. Context-table pointer misuse would directly affect address-space switching.

## Test/Build Signals
Build signal is SRMMU code compiling with the expected types in scope. Runtime signal is correct SPARC32 context switching.
