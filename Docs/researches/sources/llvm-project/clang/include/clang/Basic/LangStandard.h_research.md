# Research: sources/llvm-project/clang/include/clang/Basic/LangStandard.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/LangStandard.h`
- Defines the frontend’s model of source language kinds and standardized dialects.
- Important symbols:
  - `enum class Language` distinguishes top-level inputs such as `C`, `CXX`, `OpenCL`, `CUDA`, `HIP`, `HLSL`, `LLVM_IR`, `CIR`.
  - `LangFeatures` is a bitmask describing capabilities (`C99`, `CPlusPlus20`, `GNUMode`, `OpenCL`, `HLSL`, etc.).
  - `struct LangStandard` stores `ShortName`, `Description`, `Flags`, `Language`, and optional numeric `Version`.
  - Query helpers such as `isC23()`, `isCPlusPlus20()`, `hasRawStringLiterals()`, `allowLiteralDigitSeparator()`.
- Dependencies/configuration:
  - `Kind` is generated from `LangStandards.def`.
  - Uses `llvm::Triple` in `getDefaultLanguageStandard`.
- Integration role:
  - Converts `-std=` names into semantic feature sets and default standard selection.
  - Supplies standardized version codes consumed elsewhere by `LangOptions`.
- Risks:
  - Feature checks are all derived from `Flags`; incorrect table entries in `.def` will silently skew parser/sema behavior.
  - `hasRawStringLiterals()` intentionally encodes a GNU C special case, so consumers should not assume it is “C++11 only”.
- Study notes:
  - This header is the API; the actual standard catalog is in `LangStandards.def`.
