# Research: sources/llvm-project/clang/lib/Headers/movrsintrin.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/movrsintrin.h`
Base MOVRS scalar header under `<immintrin.h>`. It defines a default `"movrs"` target attribute, exposes x86_64-only scalar loads `_movrs_i8/_i16/_i32/_i64`, and defines `_m_prefetchrs` for the `PREFETCHRS` instruction, with a diagnostic push/pop to cast away `volatile const` without warning. Integration role is the scalar and prefetch half of MOVRS support, complementary to the AVX10.2 vector headers. Risks: x86_64-only load APIs, processor-specific prefetch effects called out explicitly, and potential confusion between simple loads and cache-management semantics.
