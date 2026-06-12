# Research: sources/linux/arch/hexagon/include/asm/kgdb.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/kgdb.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `__HEXAGON_KGDB_H__`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`, and `BUFMAX`.

## Important APIs/Data Structures
Primary callable surface: `arch_kgdb_breakpoint`. Important constants/macros: `__HEXAGON_KGDB_H__`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`, `BUFMAX`, `DBG_USER_REGS`, `DBG_MAX_REG_NUM`, and `NUMREGBYTES`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Dependencies are mostly implicit in the architecture subtree and the generic Linux interfaces this artifact targets.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `__HEXAGON_KGDB_H__`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`, and `BUFMAX` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
