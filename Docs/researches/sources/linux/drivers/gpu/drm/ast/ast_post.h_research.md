# Research: sources/linux/drivers/gpu/drm/ast/ast_post.h

## Purpose
`ast_post.h` declares shared AST POST support: DRAM timing-table entries, indirect MMIO accessors, memory-controller test helpers, and generation-specific default extended-register setup hooks.

## Important APIs/Data Structures
`struct ast_dramstruct` stores a 16-bit table index and 32-bit value. Macros such as `AST_DRAMSTRUCT_INIT()`, `AST_DRAMSTRUCT_UDELAY()`, `AST_DRAMSTRUCT_INVALID`, and `AST_DRAMSTRUCT_IS()` encode normal register writes and control commands. The exported functions are `__ast_mindwm()`, `__ast_moutdwm()`, `mmc_test()`, `mmc_test_burst()`, `ast_2000_set_def_ext_reg()`, and `ast_2300_set_def_ext_reg()`.

## Control Flow
The header itself has no executable flow. It defines the table vocabulary consumed by POST routines: hardware fields use real indexes, while `UDELAY` and `INVALID` are sentinel commands.

## Dependencies
It forward-declares `struct ast_device` and includes Linux limits/types for `U32_MAX`, fixed-width integer types, and `bool`.

## Integration Points
POST implementation files include this header to interpret DRAM timing arrays and to call shared memory-test and indirect-MMIO routines. The declarations connect old-generation register defaults with the central POST dispatcher in `ast_post.c`.

## Risks
The control-command namespace uses magic values in the 16-bit index field; table authors must avoid colliding real hardware indexes with `0xff00` and `0xffff`. Incorrect sentinel placement can make POST code walk beyond valid DRAM data.

## Test/Build Signals
Compiler type checking verifies function signatures across AST POST files. Runtime confidence comes from successful DRAM initialization on AST2000/2100/2300-era devices and memory tests passing when the timing table is applied.
