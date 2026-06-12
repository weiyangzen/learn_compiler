# Research: sources/linux/arch/m68k/fpsp040/round.S
## Purpose
`round.S` implements the FPSP rounding core. It rounds an internal extended-format operand according to requested precision and rounding mode, and it also provides shared normalization and denormalization helpers used across emulation code.

## Important APIs/Data Structures
The exported symbols are `round`, `nrm_zero`, `nrm_set`, `denorm`, and `dnrm_lp`. `round` expects `a0` to point at an internal-format operand, `d1` to encode precision in its high word and rounding mode in its low word, and `d0` to carry guard/round/sticky information. Local dispatch tables `mode_tab`, `add_to_l`, and `trunct` choose the appropriate rounding implementation. The code manipulates `USER_FPSR` to set `INEX2/AINEX` when any discarded bits are nonzero.

## Control Flow
`round` first calls `ext_grs` to derive effective guard/round/sticky bits for the requested precision. If the result is exact, it truncates precision-specific low bits and returns. Otherwise it sets inexact status and dispatches through `mode_tab` to round-to-nearest, zero, minus-infinity, or plus-infinity. The `add_ext`, `add_sgl`, and `add_dbl` routines increment the last kept bit and propagate carry into the exponent when required. `nrm_zero` and `nrm_set` normalize internal operands, while `denorm` and `dnrm_lp` shift mantissas right to create denormal forms and expose lost bits back as new guard/round/sticky state.

## Dependencies
The file only includes `fpsp.h`; it does not import external symbols in the visible section. Instead it is itself a dependency for many other FPSP objects that need rounding, normalization, or denormalization.

## Integration Points
`res_func.S`, `sint.S`, `smovecr.S`, `scale.S`, `get_op.S`, and likely other arithmetic kernels all call into this file. The contract around internal extended format, `LOCAL_SGN`, and `USER_FPSR` makes it a cross-cutting utility that standardizes how discarded bits affect inexact status.

## Risks
Rounding bugs here would affect nearly every emulated instruction. The code has separate logic for extended, single, and double precision plus tie-to-even behavior, so off-by-one errors in bit extraction or carry propagation are plausible. The interface assumes callers have already converted sign representation between IEEE and internal formats correctly.

## Test/Build Signals
The comments specify the exact register contract for `round` and explain how `ext_grs` derives sticky state for each precision. Multiple exported helpers and table-driven mode dispatch are strong signs this file is the shared numeric backend. There are no direct tests, but the explicit precision/mode mapping and mask constants form a concrete review checklist.
