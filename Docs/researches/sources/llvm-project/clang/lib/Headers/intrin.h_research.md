# Research: sources/llvm-project/clang/lib/Headers/intrin.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/intrin.h`
Purpose: MSVC-compatible `<intrin.h>` front end for Windows builds, combining architecture-specific intrinsic headers, declarations, and a subset of inline implementations.

- Important symbols/config: active only under `_MSC_VER`; otherwise falls through to `#include_next <intrin.h>`. Chooses `x86intrin.h`, `armintr.h`, `arm64intr.h`, and `arm_acle.h` based on architecture. Defines pointer-sized helper typedef macros `__LPTRINT_TYPE__` and `__IPTRINT_TYPE__`.
- Dependencies: depends on `intrin0.h`, architecture headers, hosted `setjmp.h`, compiler inline asm, and many external/compiler-provided intrinsic definitions declared but not implemented here.
- Integration role: Windows ABI compatibility layer. It exposes MSVC intrinsic spellings, mixes portable declarations with Clang inline asm implementations for things like `__movs*`, `__stos*`, port I/O, `__nop`, `__readmsr`, `__readcr3`, and `__writecr3`.
- Risks: many declarations here are privileged, architecture-specific, or ABI-sensitive (`__readcr*`, `__writecr*`, VMX/SVM helpers, FS/GS accessors, port I/O). Inline asm constraints differ between 32-bit and 64-bit x86, and some functionality is intentionally omitted for `__arm64ec__`.
- Study notes: the file is a good map of which MSVC intrinsics Clang handles via builtin headers versus raw prototypes versus explicit inline asm shims.
