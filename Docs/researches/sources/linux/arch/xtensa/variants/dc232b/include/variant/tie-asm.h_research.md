# Research: sources/linux/arch/xtensa/variants/dc232b/include/variant/tie-asm.h

## Purpose
This header provides the generated assembler save/restore macros for the `dc232b` variant's optional non-coprocessor state. It captures how thread context must preserve MAC16, conditional-store, and thread-pointer state on this older core description.

## Important APIs/Data Structures
- `XTHAL_SAS_*` bitmasks classify saved state by optional/TIE, compiler usage, and ABI role.
- `xchal_ncp_store` saves `ACCLO`, `ACCHI`, `M0`-`M3`, `SCOMPARE1`, and `THREADPTR`.
- `xchal_ncp_load` restores the same fields.
- `XCHAL_NCP_NUM_ATMPS` and `XCHAL_SA_NUM_ATMPS` are `2`, reflecting the older macro implementation that uses two temporaries for some save blocks.

## Control Flow
Macro expansion is block-oriented and simpler than the newer Cadence-generated style because there is no `alloc` parameter. The generated sequence saves compiler-used MAC16 accumulators first, then the non-default MAC16 state, then `SCOMPARE1`, then thread-global `THREADPTR`.

## Dependencies
The macros rely on generic Xtensa assembler helpers such as `xchal_sa_start` and `xchal_sa_align`, and on the older assembler syntax `rsr <reg>, ACCLO` / `wur <reg>, THREADPTR`. They must remain consistent with the `dc232b` `tie.h` save-area list and sizes.

## Integration Points
This header is consumed by low-level assembly that needs exact save ordering for `dc232b`. It is the executable form of the metadata in [`tie.h`](./tie.h_research.md) and complements [`core.h`](./core.h_research.md), which advertises the presence of `THREADPTR`, MAC16, and coprocessor support.

## Risks
This older header format differs from newer variants by lacking `alloc` handling and by requiring two temporaries, so generic save code must not assume a uniform interface. If the save-area size is computed from mismatched metadata, task-state corruption is likely.

## Test/Build Signals
Successful assembly of context-save code for `dc232b` is the first signal. Runtime validation is preserving MAC16 registers, `SCOMPARE1`, and `THREADPTR` across exceptions and task switches on a `dc232b` target.
