# Research: sources/llvm-project/clang/test/Preprocessor/init-loongarch.c

Source group: `group-006024-e167001b2680`
Grouped report: `Docs/researches/groups/group-006024-e167001b2680_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-loongarch.c`
- Purpose: broad regression suite for LoongArch predefined macros covering 32-bit vs 64-bit ABIs, Linux OS macros, optional `__int128`, FPU/ABI combinations, ISA/tuning strings, feature-bit macros, and SIMD option precedence.
- Important configuration:
  - Base targets: `loongarch32` and `loongarch64`, each with standalone and Linux triples.
  - ABI/FPU matrix: `-mabi={ilp32d,ilp32f,ilp32s,lp64d,lp64f,lp64s}` with `-mfpu={64,32,0,none}` and aliases like `-mdouble-float`, `-msingle-float`, `-msoft-float`.
  - ISA/tuning/feature matrix: `-march`, `-mtune`, and raw `-Xclang -target-feature` toggles for `lsx`, `frecipe`, `lam-bh`, `lamcas`, `ld-seq-sa`, `div32`, `scq`.
  - SIMD option precedence checks for `-mlsx`, `-mlasx`, `-mno-lsx`, `-mno-lasx`.
- Important symbols/macros:
  - ABI families: `_ILP32`/`__ILP32__` on LA32, `_LP64`/`__LP64__` on LA64.
  - LoongArch identity: `__loongarch__`, `__loongarch64` only on LA64.
  - Floating-point capability surface: `__loongarch_double_float`, `__loongarch_single_float`, `__loongarch_soft_float`, `__loongarch_hard_float`, `__loongarch_frlen`, `__loongarch_grlen`, `__loongarch_lp64`.
  - Architecture/tuning strings: `__loongarch_arch`, `__loongarch_tune`.
  - Optional architectural features: `__loongarch_frecipe`, `__loongarch_lam_bh`, `__loongarch_lamcas`, `__loongarch_ld_seq_sa`, `__loongarch_div32`, `__loongarch_scq`.
  - SIMD exposure: `__loongarch_sx`, `__loongarch_asx`, `__loongarch_asx_sx_conv`, `__loongarch_simd_width`.
  - Inline TODOs document known GCC mismatches for `UINT_FAST16`.
- Dependencies: both `clang_cc1` and `clang`, heavy `FileCheck` use, and direct target-feature injection.
- Integration role: this is effectively the preprocessor contract for LoongArch target configuration, validating that frontend macro emission tracks ABI selection, CPU tuning, and optional ISA extensions.
- Risks:
  - Command-line precedence is a major surface area; the many `-m*` and `-Xclang -target-feature` combinations are guarding exactly that.
  - Feature macros are derived, not independent; enabling/disabling one extension can change the normalized reported `__loongarch_arch`.
  - Like C-SKY, there are known GCC-compatibility differences called out inline.
- Study notes: read this in layers:
  - base LA32 vs LA64 establishes ABI/type model,
  - FPU/ABI blocks define user-visible floating-point contracts,
  - `ARCH-TUNE` and SIMD sections capture option normalization and precedence rules.
