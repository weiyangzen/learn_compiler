# Research: sources/linux/arch/alpha/math-emu/sfp-util.h

## Purpose
Supplies Alpha-specific soft-fp glue: word arithmetic helpers, divide helper wiring, endian declarations, and the macro contract expected by the generic soft-fp library.

## Important APIs/Data Structures
- Macros/constants such as `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, `udiv_qrnnd`, `UDIV_NEEDS_NORMALIZATION`, and `abort`: compile-time contract exported by this header.
- Included headers `linux/kernel.h`, `linux/sched.h`, `linux/types.h`, and `asm/byteorder.h`: upstream contracts this header extends or wraps.

## Control Flow
There is no runtime control path here. Instead, macros such as `umul_ppmm`, `udiv_qrnnd`, `add_ssaaaa`, and `sub_ddmmss` shape the code that `soft-fp` expands inside the math emulator. The `abort()` macro deliberately redirects impossible states to the `bad_insn` path in the caller.

## Dependencies
- Header dependencies: `linux/kernel.h`, `linux/sched.h`, `linux/types.h`, `asm/byteorder.h`, and `asm/fpu.h`.

## Integration Points
Included before the generic soft-fp headers so Alpha-specific arithmetic primitives and ABI assumptions are baked into the generated floating-point emulation code.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `linux/kernel.h`, `linux/sched.h`, `linux/types.h`, and `asm/byteorder.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
