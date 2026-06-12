# Research: sources/linux/arch/m68k/fpsp040/get_op.S
## Purpose
`get_op` is the operand-preparation stage shared by unsupported-format/data traps and unimplemented-instruction traps. It identifies opclass, packed-format cases, monadic versus dyadic usage, and whether source or destination operands must be normalized, denormalized, unpacked, or passed through unchanged before later emulation stages.

## Important APIs/Data Structures
The exported entry points are `.global get_op`, `uns_getop`, and `uni_getop`. The file also exports large constant tables (`PIRN`, `SMALRN`, `BIGRN`, `PTENRN`, and rounding variants) that later FMOVECR code consumes. Runtime state flows through `DY_MO_FLG`, `CMDREG1B`, `STAG`, `DTAG`, `ETEMP`, `FPTEMP`, and scratch locations like `L_SCR1`. `mk_norm` is a key helper contract: it normalizes an operand and returns a synthesized tag in `L_SCR1`.

## Control Flow
`get_op` clears `DY_MO_FLG` and branches between unsupported (`uns_getop`) and unimplemented (`uni_getop`) entry behavior based on `UFLG_TMP`. Unsupported mode first checks for move-out opclass 3, packed sources, and dyadic destination repair before it inspects the source. Unimplemented mode special-cases FMOVECR and packed operands, then fast-exits when both source and destination tags already indicate supported normalized values. For destination and source operands alike, the code distinguishes extended denormals from unnormals by testing exponent zero; denormals are left for `res_func` or `do_func`, while unnormals go through `mk_norm` and have their tag bytes rewritten on the stack.

## Dependencies
This file imports `nrm_zero`, `decbin`, and `round` directly in the visible portion and depends on several local helper labels such as `chk_dy_mo`, `pack_source`, `mk_norm`, and opclass handlers defined later in the same source. It uses the frame definitions in `fpsp.h` and provides the FMOVECR constant tables consumed by `smovecr.S`.

## Integration Points
`skeleton.S` trap stubs and higher-level FPSP handlers route unsupported and unimplemented exceptions here before either `do_func` or `res_func`. The normalized or unpacked operands written back into `ETEMP`/`FPTEMP` become the canonical inputs for downstream math kernels. The exported constant tables are also a data dependency for `smovecr.S`.

## Risks
This code is sensitive to exact opclass encoding and tag semantics. The fast path that exits when both tags look normal assumes upstream tagging is correct; a stale tag would skip mandatory normalization. The dual role of the file as both preprocessing logic and a repository of FMOVECR tables increases maintenance coupling.

## Test/Build Signals
The leading comments are unusually explicit about opclass semantics, unsupported versus unimplemented behavior, and when the 040 will be retried versus fully emulated. The large exported constant tables and multiple public entry points signal that this file is central in the FPSP link graph. No self-tests exist; correctness depends on tag transitions and helper calls matching the documented operand-state machine.
