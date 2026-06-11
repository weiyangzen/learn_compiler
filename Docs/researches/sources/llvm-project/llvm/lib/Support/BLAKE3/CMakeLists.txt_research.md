# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/CMakeLists.txt

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/CMakeLists.txt`
- Purpose: configures LLVM’s embedded BLAKE3 sources, including architecture-specific assembly fast paths.
- Important symbols/configuration: `LLVM_BLAKE3_FILES`; `CAN_USE_ASSEMBLER`; `disable_blake3_x86_simd()` adds `BLAKE3_NO_AVX512`, `BLAKE3_NO_AVX2`, `BLAKE3_NO_SSE41`, `BLAKE3_NO_SSE2`; platform branches select MASM, GNU Windows, or Unix assembly files for x86-64; AVX-512 assembly sources get `-mavx512vl`; final target is `add_library(LLVMSupportBlake3 OBJECT EXCLUDE_FROM_ALL ...)`.
- Dependencies/configuration: uses `check_symbol_exists`, `enable_language(ASM_MASM)`, `llvm_update_compile_flags`, and shared-library export handling via `LLVM_EXPORTS`.
- Integration role: build-system glue that decides whether LLVM ships BLAKE3 with portable C only or with x86 SIMD assembly accelerators.
- Risks: architecture detection is build-environment-sensitive, especially for Windows variants and macOS universal builds. Disabling assembly also globally disables x86 SIMD via compile definitions, so performance can change significantly by config.
- Study notes: this file explains why multiple implementations exist and which compile-time macros gate them.
