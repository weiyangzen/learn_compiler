# Research: sources/llvm-project/clang/lib/Headers/immintrin.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/immintrin.h`
Purpose: master x86/x64 intrinsic umbrella header plus a small set of directly defined intrinsics not delegated to narrower headers.

- Important symbols/config: hard architecture gate at top (`__i386__` or `__x86_64__` only). The file bulk-includes the x86 intrinsic family from MMX through AVX-512, AMX, TSX, MOVRS, AVX10.2, Key Locker, SGX, etc.
- Dependencies: depends on the many included headers and on builtins such as `__builtin_ia32_rdpid`, `__builtin_ia32_rdrand*`, `__builtin_ia32_rdfsbase*`, `__builtin_bswap*`, plus inline GNU asm for HLE interlocked operations under `_MSC_VER && __has_extension(gnu_asm)`.
- Integration role: central public include for Intel intrinsics. The local additions fill gaps for instructions like `RDPID`, `RDRAND`, `FSGSBASE`, `MOVBE`, and HLE-flavored interlocked ops.
- Risks: runtime CPU support is assumed via per-function `__target__` attributes, so compile-time acceptance does not imply safe execution on unsupported CPUs. `_rdrand64_step` on 32-bit x86 emulates with two 32-bit draws, which changes failure behavior versus a native single instruction. MOVBE helpers deliberately use packed/may-alias structs to force unaligned access.
- Study notes: the file shows the header aggregation strategy Clang uses for x86 and the pattern of defining only a few residual intrinsics locally when no dedicated header exists or when MSVC-compatibility assembly shims are needed.
