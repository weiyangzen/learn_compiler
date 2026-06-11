# Research: sources/llvm-project/clang/test/CodeGen/AArch64/soft-float-abi.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/soft-float-abi.c`
Purpose: positive IR test for AArch64 soft-float ABI lowering, contrasting it with hard-float lowering.

Important symbols/configuration: `RUN` lines build once with `+fp-armv8 -target-abi aapcs` and once with `-fp-armv8 -target-abi aapcs-soft`. `CHECK`/`HARD`/`SOFT` prefixes compare function signatures, HFA coercion, and `va_list` access paths. It covers scalar FP types, HFA structs, and `va_arg(double)` behavior.

Dependencies/integration role: depends on Clang ABI lowering and the backend convention that FP values still appear as FP IR types even when passed in integer registers later. This file is the positive companion to the diagnostic test above.

Risks: comments explicitly leave vector-type behavior undefined for soft-float, so that area is intentionally untested here. The distinction between frontend IR shape and backend register assignment is easy to misunderstand.

Study notes: the most useful contrast is `test10`/`test11`: under soft-float, HFA/HVA-like aggregates lose special treatment and are coerced to integer containers; `va_list` layout stays constant, but the save area consulted for FP arguments changes.
