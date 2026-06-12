# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/fmv/elf_aux_info.inc

## Purpose
Provides the elf_aux_info AArch64 FMV initialization path that reads OS auxiliary-vector hardware capabilities.

## Important APIs/Data Structures
Defines the platform-specific initializer consumed by `aarch64.c` to populate `__aarch64_cpu_features.features`. It uses the common HWCAP mapping helpers when available.

## Control Flow
The fragment obtains HWCAP and HWCAP2 values using the platform mechanism, then invokes the shared mapping code to set feature bits. Android also accounts for its platform-specific auxv access constraints.

## Dependencies
Depends on the surrounding include context from `aarch64.c`, including `aarch64/fmv/hwcap.inc` and platform auxv declarations.

## Integration Points
Selected by preprocessor branches in `aarch64.c` for the matching OS.

## Risks
Missing auxv values produce conservative feature sets; wrong platform guards can compile the wrong reader. Constructor timing must happen before FMV dispatch queries.

## Test/Build Signals
Build on the target OS and compare detected feature bits against known `/proc` or auxv capabilities.
