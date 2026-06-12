# Research: sources/gcc/zlib/contrib/masmx64/gvmat64.asm

## Purpose
- This file is the x86-64 MASM implementation of zlib's `longest_match()` hot path for deflate. It replaces the C search loop with a hand-tuned matcher specialized for Microsoft x64 calling conventions.
- It is written to support both stock zlib and Info-ZIP builds through conditional assembly, so the same source can serve as an optimized back-end for two related deflate implementations.

## Important APIs/Data Structures
- The exported routines are `longest_match` and `match_init`; `match_init` is effectively a stub while `longest_match` does all useful work.
- The file encodes `deflate_state` layout through hard-coded field offsets such as `window_ad`, `prev_ad`, `strstart`, `match_start`, `Lookahead`, `prev_length`, `good_match`, and `nice_match`.
- Register allocation is part of the contract: `r8d` tracks `cur_match`, `r10` the window base, `r11d` the current best length, `r12w` the starting two-byte signature, and `r13` the scan pointer alignment state.

## Control Flow
- The prologue saves non-volatile registers, loads the `deflate_state`, derives `wmask`, reduces `chain_length` when `prev_length >= good_match`, and clamps `nice_match` against `lookahead` in the zlib configuration.
- The main lookup loop walks the `prev` chain, first pruning candidates by comparing the starting and trailing two-byte signatures before entering the expensive byte-compare path.
- When a candidate survives pruning, the code compares up to `MAX_MATCH` bytes in 8-byte chunks, computes the exact mismatch location, updates `match_start` and `best_len`, and exits early when `nice_match` or `MAX_MATCH` is reached.

## Dependencies
- The implementation depends on MASM64 syntax, the Microsoft x64 ABI, and the exact packing and field order of `deflate_state` from zlib/Info-ZIP.
- It assumes zlib-version-dependent structure drift is corrected by constants such as `zlib1222add`; the comments explicitly warn that the offsets must be adjusted when the upstream state layout changes.

## Integration Points
- Projects integrate this file by assembling it with `ml64.exe` and linking the resulting object while defining `ASMV` in the surrounding zlib build.
- The routine writes back `s->match_start` and returns the best match length, so it plugs directly into deflate's normal lazy matching and hash-chain traversal logic without changing the higher-level compressor flow.

## Risks
- The code is brittle against any `deflate_state` layout change; a silent offset mismatch would produce memory corruption or incorrect matches instead of a compile-time failure.
- Because it is handwritten assembly with dual zlib/Info-ZIP paths, maintenance cost is high and behavioral parity with the C reference implementation is difficult to validate by inspection alone.

## Test/Build Signals
- The header comments include concrete build commands such as `ml64.exe /Flgvmat64 /c /Zi gvmat64.asm`, which is the primary build signal for this file.
- There is no dedicated self-test here; validation is implicit through zlib compression regressions and by successfully linking the object into an `ASMV`-enabled deflate build.
