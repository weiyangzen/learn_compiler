# Research: sources/llvm-project/clang/lib/Headers/shaintrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/shaintrin.h`
Purpose: exposes x86 SHA-1 and SHA-256 intrinsics.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("sha")` and `__min_vector_width__(128)`.
- SHA-1 APIs: `_mm_sha1rnds4_epu32`, `_mm_sha1nexte_epu32`, `_mm_sha1msg1_epu32`, `_mm_sha1msg2_epu32`.
- SHA-256 APIs: `_mm_sha256rnds2_epu32`, `_mm_sha256msg1_epu32`, `_mm_sha256msg2_epu32`.

Dependencies:
- Builtins `__builtin_ia32_sha1*` and `sha256*`.
- One API (`_mm_sha1rnds4_epu32`) is macro-based to enforce immediate operand passing.

Integration role:
- Canonical header layer for Intel SHA extensions, with detailed operation comments for message schedule and round helpers.

Risks:
- Immediate operand requirement on `_mm_sha1rnds4_epu32` means non-constant `M` likely fails to compile or mis-lower.
- SHA state packing order differs from naïve `(A,B,C,D,E,...)` memory layouts; the comments must be followed carefully.

Study notes:
- This file mirrors Intel’s split functional decomposition: nexte/message helpers/rounds helpers.
- Distinguish macro vs inline function entries; only the rounds4 SHA-1 helper is macroized here.
