# Research: sources/linux/arch/m68k/fpsp040/smovecr.S
## Purpose
`smovecr.S` emulates the 68040 `FMOVECR` instruction by returning one of the predefined constant ROM values in the user’s requested precision and rounding mode.

## Important APIs/Data Structures
The exported entry point is `.global smovcr`. The file imports rounding helpers `nrm_set` and `round` plus the constant tables `PIRN`, `PIRZRM`, `PIRP`, `SMALRN`, `SMALRZRM`, `SMALRP`, `BIGRN`, `BIGRZRM`, and `BIGRP` that are defined in `get_op.S`. It uses `CMDREG1B` to extract the constant selector, `USER_FPCR` to extract precision and rounding mode, `USER_FPSR` for inexact bits, and scratch slots `L_SCR1` and `FP_SCR1`.

## Control Flow
`smovcr` decodes the 7-bit constant offset and the user rounding mode. It classifies the offset into one of four groups: `pi`, small constants, big constants, or architecturally defined zero returns for unused selector ranges. For `pi` and the table-backed constant ranges, it chooses the appropriate rounding-mode-specific base table and determines whether the architectural result should set inexact status via `set_finx`. If the user precision is extended, it loads the selected 12-byte constant directly into `fp0`. For single or double precision, it copies the constant into `FP_SCR1`, converts it to the internal format expected by `round`, calls `round`, restores IEEE sign encoding, and returns the rounded value in `fp0`.

## Dependencies
The file depends on the constant tables exported by `get_op.S` and on the shared rounding backend in `round.S`. It includes `fpsp.h` for command-word and scratch offsets.

## Integration Points
`do_func.S` identifies FMOVECR specially and jumps here directly instead of going through the normal jump-table index. The file also participates in shared exception semantics by setting `USER_FPSR` inexact bits when the chosen constant is not exact in the requested mode/precision.

## Risks
The implementation depends on the architecture’s sparse constant-selector map; wrong range tests would silently return zero or the wrong constant. The exact/inexact classification is table/range based rather than computed dynamically, so it must stay synchronized with the baked-in constants. Precision-specific rounding also assumes the imported tables are stored in unrounded extended form.

## Test/Build Signals
The header comment clearly states that the routine returns a constant at the offset given in the instruction field. Cross-file data dependencies are explicit through the imported tables from `get_op.S`. There is no self-test code, but the grouped selector ranges and inexact-setting labels provide a concrete behavior map.
