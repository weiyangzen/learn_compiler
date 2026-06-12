# Research: sources/linux/arch/xtensa/variants/de212/include/variant/tie-asm.h

## Purpose
This generated assembler header defines how the `de212` variant saves and restores its optional non-coprocessor architectural state. It is smaller than the `csp`/`dc233c` versions because `de212` lacks `THREADPTR`, boolean registers, and coprocessors.

## Important APIs/Data Structures
- `XTHAL_SAS_*` and `XTHAL_SAS3(...)` define the selection masks used by save/restore callers.
- `xchal_ncp_store` saves `ACCLO`, `ACCHI`, `SCOMPARE1`, and `M0`-`M3`.
- `xchal_ncp_load` restores those same registers.
- `XCHAL_NCP_NUM_ATMPS` and `XCHAL_SA_NUM_ATMPS` are `1`.

## Control Flow
The macros are emitted in two blocks: compiler-used caller-saved MAC16 accumulators first, then caller-saved non-default state containing `SCOMPARE1` and the four MAC16 working registers. `select` and `alloc` determine whether a block is materialized or only accounted for in offset progression.

## Dependencies
The file depends on generic Xtensa assembler save-area helpers and assembler recognition of `ACCLO`, `ACCHI`, `SCOMPARE1`, and `M0`-`M3`. It must stay synchronized with the `de212` `tie.h` register list and save-area sizing.

## Integration Points
Low-level assembly for `de212` uses these macros whenever extra architectural state must survive traps or context switches. Their reduced register inventory reflects the feature matrix in [`core.h`](./core.h_research.md), especially the absence of `THREADPTR` and boolean state.

## Risks
Code shared with richer variants may over-allocate or over-save nonexistent state. The caller must still respect the generated offsets and alignment even though the saved register set is smaller, or the MAC16/conditional-store state will be corrupted.

## Test/Build Signals
The best build-time signal is successful assembly of state-save code that includes this header. Runtime signals are correct preservation of MAC16 and `SCOMPARE1` state across exceptions while confirming that no thread-pointer or coprocessor state is expected.
