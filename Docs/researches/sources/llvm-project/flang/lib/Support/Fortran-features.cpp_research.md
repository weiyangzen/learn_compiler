# Research: sources/llvm-project/flang/lib/Support/Fortran-features.cpp

## Purpose
Implements language-feature and warning controls, including CLI spelling normalization, feature groups, deprecated spellings, and default standard/extension policy.

## Important APIs/Data Structures
Central type is `LanguageFeatureControl`; helpers convert CamelCase enum names to lowercase-hyphen CLI names and manage `LanguageControlFlag` lookups.

## Control Flow
The file is intentionally small: public helpers convert or initialize one piece of shared support state and return immediately to callers. Error/unknown cases either produce default enum values, initialized defaults, or fatal diagnostics depending on the support API contract.

## Dependencies
Depends on the corresponding `flang/Support` or `flang/Common` header and, where needed, LLVM command-line/string/raw-stream support or MLIR support classes. It is built into the `FortranSupport` library by the local CMake file.

## Integration Points
Integrated through `FortranSupport`, which is linked by tools such as `flang`, `bbc`, `tco`, `fir-opt`, and semantic/lowering libraries. These helpers shape command-line behavior, diagnostic text, feature gates, and debug/timing output.

## Risks
Risks are mostly cross-cutting because small spelling/default changes alter command-line compatibility, test baselines, feature gating, or version output. Global command-line options also risk duplicate registration if linked incorrectly.

## Test/Build Signals
Build signal is `FortranSupport` compiling and linking. Test signals include driver option tests, feature-control unit tests, OpenMP lowering tests, version-output checks, and any tool invocation depending on the affected support option.
