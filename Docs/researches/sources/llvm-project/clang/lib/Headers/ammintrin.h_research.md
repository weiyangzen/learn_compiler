# Research: sources/llvm-project/clang/lib/Headers/ammintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/ammintrin.h`
- Purpose: exposes AMD SSE4a intrinsics for bit extract/insert and non-temporal scalar stores on x86/x86_64.
- Symbols/configuration: gated to `__i386__`/`__x86_64__`; includes `<pmmintrin.h>`; `__DEFAULT_FN_ATTRS` forces `target("sse4a")` and 128-bit minimum vector width.
- Dependencies/integration: mostly thin wrappers over Clang x86 builtins like `__builtin_ia32_extrq*`, `insertq*`, `movntsd`, and `movntss`; integrates into the broader `<x86intrin.h>`/`<immintrin.h>` family.
- Risks/study notes: extract/insert semantics explicitly permit undefined behavior for invalid `len`/`idx` combinations; some APIs are macros, so argument evaluation/casting behavior matters when debugging.
