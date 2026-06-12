# Research: sources/linux/arch/xtensa/variants/fsf/include/variant/tie-asm.h

## Purpose
This generated assembler header supplies the `fsf` variant's optional-state save/restore logic. It is extremely small: the only saved item is `THREADPTR`.

## Important APIs/Data Structures
- `XTHAL_SAS_*` bitmasks classify save categories.
- `xchal_ncp_store` saves only `THREADPTR`.
- `xchal_ncp_load` restores only `THREADPTR`.
- `XCHAL_NCP_NUM_ATMPS` and `XCHAL_SA_NUM_ATMPS` are both `1`.

## Control Flow
Each macro has one conditional block: if the caller's `select` mask includes compiler-used global optional state, the macro aligns the save area, reads or writes `THREADPTR`, and advances the offset by four bytes. There are no coprocessor or MAC/boolean save blocks.

## Dependencies
The header depends on generic Xtensa assembler save-area helpers and on assembler support for `rur`/`wur` `THREADPTR` accesses. It is logically tied to the `fsf` `core.h` feature bit `XCHAL_HAVE_THREADPTR == 1`.

## Integration Points
Any `fsf` context-save path that needs to preserve thread-local state will use these macros. In principle they should pair with the declarative metadata in [`tie.h`](./tie.h_research.md).

## Risks
There is a notable mismatch risk here: `fsf` `tie-asm.h` saves `THREADPTR`, but `fsf` `tie.h` declares zero non-coprocessor save area and an empty register list. Consumers that rely on `tie.h` for sizing and `tie-asm.h` for execution could diverge badly.

## Test/Build Signals
Build-time success only proves the assembler accepts the macros. Runtime validation should specifically check that `THREADPTR` survives exceptions and task switches on `fsf`, because that is the one state element this header handles and the one most exposed to the metadata mismatch.
