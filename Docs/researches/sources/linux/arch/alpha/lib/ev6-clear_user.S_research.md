# Research: sources/linux/arch/alpha/lib/ev6-clear_user.S

## Purpose
Implements an EV6-tuned `__clear_user`, combining exception-safe user zeroing with deep loop unrolling and `wh64` hints for large clears.

## Important APIs/Data Structures
- Exported symbol: `__clear_user`.
- Fault wrapper macro `EX(...)` and labels such as `$headalign`, `$alignmod64`, `$bigalign`, `$do_wh64`, `$trailquad`, `$trailbytes`, `$onebyte`, `$exception`.

## Control Flow
The routine computes alignment and remaining length, fixes any misaligned head, then for large aligned regions first aligns to 64-byte boundaries and enters a heavily unrolled `wh64`-assisted loop. Smaller aligned remainders use a quadword loop, and final bytes fall back to a byte loop. Faulting stores jump through exception-table fixups to return with the remaining-byte count preserved in `$0`.

## Dependencies
- Linux export support and Alpha exception-table conventions.
- EV6 tuning assumptions documented in comments and selected via `CONFIG_ALPHA_EV6`.

## Integration Points
- Replaces generic `__clear_user` in EV6-targeted builds.
- Used by higher-level user-access helpers that expect Alpha leftover-byte semantics.

## Risks
- The interleaving of performance scheduling and semantic requirements makes maintenance difficult.
- Partial-progress accounting on interrupts/faults is intentionally approximate in the large loop, which is a tradeoff noted by comments.
- EV6-specific scheduling can regress if edited without hardware understanding.

## Test/Build Signals
- Build selects this file in EV6 configurations and emits exception-table entries.
- Runtime validation is correct partial return semantics and fast clearing on large user buffers.
