# Research: sources/linux/arch/xtensa/variants/csp/include/variant/tie-asm.h

## Purpose
This generated header provides assembler macros for saving and restoring the `csp` variant's non-coprocessor optional/TIE state. It is the low-level contract used by context-switch and exception-save assembly paths.

## Important APIs/Data Structures
- `XTHAL_SAS_*` constants classify state by optional-vs-TIE, compiler usage, and ABI lifetime.
- `xchal_ncp_store` saves `THREADPTR`, `ACCLO`, `ACCHI`, `BR`, `SCOMPARE1`, and `M0`-`M3` into a caller-supplied save area.
- `xchal_ncp_load` restores the same state in the reverse direction.
- `XCHAL_NCP_NUM_ATMPS` and `XCHAL_SA_NUM_ATMPS` both equal `1`, documenting the temporary-register budget needed by callers.

## Control Flow
The macros execute in ordered blocks selected by the `select` and `alloc` bitmasks. Expansion starts with thread-global compiler-used state (`THREADPTR`), then compiler-used caller-saved MAC16 accumulators, then caller-saved state not normally used by the compiler (`BR`, `SCOMPARE1`, `M0`-`M3`). Alignment and offset bookkeeping are handled by `xchal_sa_start` and `xchal_sa_align`.

## Dependencies
This file depends on generic Xtensa save-area helper macros and on the assembler recognizing Xtensa special-register mnemonics such as `rur.THREADPTR` and `rsr.ACCLO`. It must stay in sync with the `csp` `tie.h` save-area sizes and register list.

## Integration Points
Assembly save/restore paths in the kernel can include this header to materialize exact state-save sequences for the `csp` core. The macro ordering and offsets are the executable counterpart to the declarative metadata in [`tie.h`](./tie.h_research.md).

## Risks
The save area must be 4-byte aligned and sized correctly by the caller. If a consumer uses a `select` mask inconsistent with the size metadata from `tie.h`, state corruption is possible. The header also assumes the assembler toolchain supports the exact generated register names.

## Test/Build Signals
Successful assembly of context-switch or exception code is the main build-time signal. Runtime confidence comes from preserving `THREADPTR`, boolean state, MAC16 state, and conditional-store state across traps and task switches on the `csp` variant.
