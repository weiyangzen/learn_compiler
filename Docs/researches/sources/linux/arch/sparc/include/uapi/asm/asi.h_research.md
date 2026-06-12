# Research: sources/linux/arch/sparc/include/uapi/asm/asi.h

## Purpose
Publishes SPARC Address Space Identifier constants for multiple SPARC generations, from sun4c/sun4m through V9, Niagara, sun4v, and LEON.

## Important APIs/Data Structures
- Defines large families of `ASI_*` constants for MMU registers, cache diagnostics, bypass accesses, interrupt dispatch, block load/store operations, and implementation-specific control spaces.
- Includes legacy V8 values such as `ASI_CONTROL`, `ASI_SEGMAP`, `ASI_PTE`, and V9/sun4v values such as `ASI_P`, `ASI_S`, `ASI_IMMU`, `ASI_DMMU`, `ASI_INTR_*`, and `ASI_BLK_*`.

## Control Flow
No executable control flow exists. The header supplies symbolic ASI numbers used by inline assembly and assembly files to choose alternate address spaces for loads, stores, cache/TLB maintenance, and privileged register access.

## Dependencies
Self-contained macro header.

## Integration Points
Widely integrated across the SPARC port, including trap handlers, MMU code, cache management, AUXIO/current-task macros, and the swab helpers in `asm/swab.h`.

## Risks
Extremely high semantic risk if edited incorrectly: ASI numbers are hardware-defined, often implementation-specific, and misuse can break cache/TLB behavior or cause privileged faults. The file also mixes overlapping encodings whose meaning depends on CPU generation.

## Test/Build Signals
Build signal is broad compile coverage wherever SPARC inline assembly references these constants. Runtime validation depends on correct behavior of low-level assembly paths.
