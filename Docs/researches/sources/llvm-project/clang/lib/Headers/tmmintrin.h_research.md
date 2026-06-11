# Research: sources/llvm-project/clang/lib/Headers/tmmintrin.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/tmmintrin.h`
Provides SSSE3 intrinsics for x86/x64, layered on `<pmmintrin.h>` with `__target__("ssse3")` and `__min_vector_width__(128)`. Important symbols include vector helper macros `__trunc64`/`__zext128`, absolute-value/horizontal-add-sub/shuffle/sign/maddubs/mulhrs intrinsics, and a mix of direct builtins and vector builtins; integration role is bridging both MMX-sized (`__m64`) and XMM-sized (`__m128i`) SSSE3 operations into C APIs. Risks/study notes: the header mixes 64-bit MMX compatibility forms with 128-bit forms, many operations are saturation-sensitive, and immediate-control macros like `_mm_alignr_epi8` must match instruction constraints.
