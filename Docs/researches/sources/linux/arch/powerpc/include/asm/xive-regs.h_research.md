# Research: sources/linux/arch/powerpc/include/asm/xive-regs.h

## Purpose
Defines register offsets, bitfields, and ESB/TIMA constants for the XIVE interrupt controller hardware interface.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_XIVE_REGS_H, XIVE_ESB_STORE_EOI, XIVE_ESB_LOAD_EOI, XIVE_ESB_GET, XIVE_ESB_SET_PQ_00, XIVE_ESB_SET_PQ_01, XIVE_ESB_SET_PQ_10, XIVE_ESB_SET_PQ_11

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Notable compile-time symbols: _ASM_POWERPC_XIVE_REGS_H, XIVE_ESB_STORE_EOI, XIVE_ESB_LOAD_EOI, XIVE_ESB_GET, XIVE_ESB_SET_PQ_00, XIVE_ESB_SET_PQ_01, XIVE_ESB_SET_PQ_10, XIVE_ESB_SET_PQ_11, XIVE_ESB_LD_ST_MO, XIVE_ESB_VAL_P

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Its main dependency surface is local architecture headers and generic kernel helpers.

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
