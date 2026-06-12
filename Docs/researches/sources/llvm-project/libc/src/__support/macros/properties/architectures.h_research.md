# Research: sources/llvm-project/libc/src/__support/macros/properties/architectures.h

## Purpose
Detects target architecture families through compiler predefined macros and defines libc architecture property macros.

## Important APIs/Data Structures
- Defines macros such as `LIBC_TARGET_ARCH_IS_X86_64`, `LIBC_TARGET_ARCH_IS_AARCH64`, `LIBC_TARGET_ARCH_IS_ANY_RISCV`, and GPU/VM group macros.
- Architecture group macros aggregate related targets, for example `LIBC_TARGET_ARCH_IS_X86` and `LIBC_TARGET_ARCH_IS_ANY_ARM`.

## Control Flow
- Detection is entirely preprocessor-driven using compiler macros like `__x86_64__`, `__aarch64__`, `__riscv`, `__NVPTX__`, and MSVC target macros.
- VM/GPU detection suppresses some host architecture definitions for virtual targets.

## Dependencies
- No header includes; depends only on compiler predefined macros.

## Integration Points
- Consumed by config, CPU feature detection, type properties, and platform-specific libc code.
- Provides common group macros so downstream code does not repeat target condition logic.

## Risks
- New architectures or compiler macro spellings require manual updates.
- Cross-compilation correctness depends on the compiler providing target macros for the requested target, not the build host.

## Test/Build Signals
- Preprocessor tests should compile for every supported target triple and verify the expected macro set.
- GPU and VM target tests should confirm host CPU macros are not incorrectly enabled.
