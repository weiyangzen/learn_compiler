# Research: sources/linux/arch/xtensa/variants/dc233c/include/variant/tie-asm.h

## Purpose
This header provides generated assembly macros to save and restore the `dc233c` variant's optional non-coprocessor state. It is the concrete context-save implementation companion to the declarative `tie.h` metadata.

## Important APIs/Data Structures
- `XTHAL_SAS_*` and `XTHAL_SAS3(...)` provide selection bitmasks for filtering saved state.
- `xchal_ncp_store` saves `THREADPTR`, `ACCLO`, `ACCHI`, `M0`-`M3`, and `SCOMPARE1`.
- `xchal_ncp_load` restores those fields.
- `XCHAL_NCP_NUM_ATMPS` and `XCHAL_SA_NUM_ATMPS` are `1`, so callers need only one temporary register.

## Control Flow
The macro order is explicit: first thread-global compiler-used `THREADPTR`, then compiler-used MAC16 accumulators, then caller-saved non-default state (`M0`-`M3` and `SCOMPARE1`). `select` and `alloc` control which blocks are emitted versus merely skipped in the offset calculation.

## Dependencies
The file depends on generic Xtensa save-area helpers and on assembler support for special-register accesses like `rur.THREADPTR`, `rsr.ACCLO`, and `wsr.M0`. It must agree with the save-area sizes and order declared in the matching `dc233c` `tie.h`.

## Integration Points
The macros are integrated by low-level context-switch, signal, or exception-save assembly for `dc233c`. Their register inventory aligns with the feature bits from [`core.h`](./core.h_research.md), especially `THREADPTR`, MAC16, and conditional-store support.

## Risks
The caller must provide a correctly aligned pointer and a save-area size that matches `tie.h`. Because boolean registers are absent on this variant, code copied from `csp`-style save paths must not assume the `BR` block exists.

## Test/Build Signals
Assembly success is the first indicator. Runtime confidence comes from stable preservation of `THREADPTR`, MAC16 accumulators, `M0`-`M3`, and `SCOMPARE1` across traps and task switches on a `dc233c` system.
