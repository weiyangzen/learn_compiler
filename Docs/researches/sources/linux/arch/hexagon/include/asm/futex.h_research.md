# Research: sources/linux/arch/hexagon/include/asm/futex.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/futex.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_HEXAGON_FUTEX_H`, and `__futex_atomic_op`.

## Important APIs/Data Structures
Primary callable surface: `arch_futex_atomic_op_inuser`, and `futex_atomic_cmpxchg_inatomic`. Important constants/macros: `_ASM_HEXAGON_FUTEX_H`, and `__futex_atomic_op`. Direct dependencies exposed in the file include `linux/futex.h`, `linux/uaccess.h`, and `asm/errno.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `linux/futex.h`, `linux/uaccess.h`, and `asm/errno.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_HEXAGON_FUTEX_H`, and `__futex_atomic_op` may silently break callers. This file touches fault-tolerant copy or user-access style paths, so error handling around inaccessible memory is a concrete correctness risk.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
