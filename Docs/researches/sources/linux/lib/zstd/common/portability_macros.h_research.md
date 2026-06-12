# Research: sources/linux/lib/zstd/common/portability_macros.h

## Purpose
`portability_macros.h` defines compile-time portability and feature-detection macros shared by C and assembly code. In this kernel copy it mainly normalizes compiler feature probes, declares assembly symbol visibility helpers, and fixes zstd assembly/BMI2 feature toggles.

## Important APIs/Data Structures
- Compatibility definitions for `__has_attribute`, `__has_builtin`, and `__has_feature` allow portable preprocessor checks on non-Clang compilers.
- `ZSTD_HIDE_ASM_FUNCTION(func)` emits platform-specific hidden/private assembly symbol directives for ELF and Apple targets.
- `DYNAMIC_BMI2` is computed from compiler, target architecture, and compile-time BMI2 support.
- `ZSTD_ASM_SUPPORTED` is defined as supported in this file, while `ZSTD_ENABLE_ASM_X86_64_BMI2` is set to `0` in this kernel snapshot.
- `ZSTD_CET_ENDBRANCH` is optionally populated from `<cet.h>` on x86 ELF targets and otherwise expands empty.

## Control Flow
There is no runtime control flow. The header participates in preprocessing for both C and assembly units, deciding whether zstd code can compile BMI2-specific functions, runtime dispatch wrappers, assembly symbol attributes, and CET branch markers.

## Dependencies
- The file intentionally avoids C declarations because it is shared with assembly sources.
- Optional inclusion of `<cet.h>` occurs only when targeting x86 ELF and `__has_include` reports that the header exists.

## Integration Points
- `compiler.h` and entropy implementations consume `DYNAMIC_BMI2` and target attributes for BMI2-specialized functions.
- Assembly files can consume `ZSTD_HIDE_ASM_FUNCTION()` and `ZSTD_CET_ENDBRANCH`.
- Huffman and FSE compression/decompression use dynamic BMI2 conditionals in their dispatch wrappers.

## Risks
- Enabling assembly or BMI2 inconsistently with the kernel build environment can produce unsupported instructions or missing symbols.
- Because this header is assembly-compatible, adding C syntax or declarations would break assembly consumers.
- `ZSTD_ENABLE_ASM_X86_64_BMI2` is hard-disabled here; assuming upstream defaults without checking this file would misrepresent the kernel build.

## Test/Build Signals
- x86 and non-x86 builds validate preprocessor branches.
- Builds with and without `__BMI2__`, GCC/Clang target attributes, and CET headers validate feature detection.
- Successful assembly preprocessing is a key signal because the header is not C-only.
