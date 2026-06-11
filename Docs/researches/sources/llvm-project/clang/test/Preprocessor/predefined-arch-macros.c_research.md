# Research: sources/llvm-project/clang/test/Preprocessor/predefined-arch-macros.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/predefined-arch-macros.c`
Purpose: exhaustive regression test for target-specific predefined macros emitted by the preprocessor across many architectures, CPUs, ABIs, and feature flags. It is dominated by `RUN:` lines invoking `%clang -E -dM` and `FileCheck` prefixes to validate macro presence, absence, and invalid flag combinations.

Important symbols/configuration: x86 coverage is especially broad, checking `-march`, `-m32`/`-m64`, target triples, feature macros like `__SSE*__`, `__AVX*__`, `__AMX*__`, `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_*`, tuning macros such as `__tune_corei7__`, and newer Intel/AMD CPU aliases. The file also validates PPC (`__VSX__`, `__HTM__`, `__CRYPTO__`), SPARC endianness and v9 markers, SystemZ `__ARCH__`/`__VX__`, GPU targets like `__CUDA_ARCH__`, `__AMDGCN__`, `__R600__`, AVR address-space macros like `__flash`, and atomics exposure on M68k, Hexagon, VE, WebAssembly, and LoongArch.

Dependencies/integration role: depends on Clang driver and cc1 predefined-macro logic plus LLVM’s lit/FileCheck harness. It is a cross-target contract test for frontend ABI/toolchain-visible macro behavior.

Risks/study notes: high-maintenance and intentionally brittle, because any backend feature-table change, CPU alias adjustment, or target-default policy shift can break many checks. The x86 blocks also encode subtle distinctions between CPU identity macros, tune macros, feature bits, and 32-bit vs 64-bit legality, so this file is a good map of user-visible target modeling.
