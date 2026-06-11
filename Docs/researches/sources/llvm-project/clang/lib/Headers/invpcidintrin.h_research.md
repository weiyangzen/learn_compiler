# Research: sources/llvm-project/clang/lib/Headers/invpcidintrin.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/invpcidintrin.h`
Purpose: single-intrinsic header for `INVPCID`, included only through `<immintrin.h>`.

- Important symbols/config: hard include-order check against direct inclusion; exposes `_invpcid(unsigned int __type, void *__descriptor)` with `__target__("invpcid")`.
- Dependencies: one builtin, `__builtin_ia32_invpcid`.
- Integration role: narrow wrapper that slots into the larger x86 intrinsic ecosystem via `immintrin.h`.
- Risks: instruction availability and descriptor correctness are entirely the caller’s responsibility; the wrapper performs no structural validation on `__descriptor`.
- Study notes: minimal example of the per-instruction-header pattern used throughout the x86 intrinsic set.
