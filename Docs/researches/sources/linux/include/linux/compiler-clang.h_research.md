# Research: sources/linux/include/linux/compiler-clang.h

## Purpose
Defines Clang-specific compiler feature glue for the common kernel compiler abstraction. It maps sanitizer feature detection, diagnostics pragmas, inline-assembly constraints, and selected attributes into names used by the rest of the kernel.

## Important APIs/Data Structures
The header defines `KASAN_ABI_VERSION`, sanitizer feature macros such as `__SANITIZE_ADDRESS__`, `__SANITIZE_HWADDRESS__`, `__SANITIZE_THREAD__`, and `__SANITIZE_MEMORY__`, plus attributes like `__no_sanitize_address`, `__no_sanitize_thread`, `__no_sanitize_undefined`, `__no_sanitize_memory`, `__no_kmsan_checks`, `__no_sanitize_coverage`, and `__noscs`. It also provides `__diag_clang*` diagnostic helpers and Clang-friendly `ASM_INPUT_G`, `ASM_INPUT_RM`, and `ASM_OUTPUT_RM` constraints.

## Control Flow
There is no runtime control flow. Preprocessor branches inspect Clang `__has_feature()` and version macros, then expose the correct definitions before generic compiler headers consume them.

## Dependencies
This file must be included only through `compiler_types.h`, enforced by checking `__LINUX_COMPILER_TYPES_H`. It depends on Clang builtins/features and on kernel config symbols such as `CONFIG_ARCH_USE_BUILTIN_BSWAP`.

## Integration Points
The definitions are consumed by sanitizer-instrumented code, low-level no-instrumentation paths, diagnostic suppression blocks, inline assembly wrappers, KMSAN/KASAN/KCSAN code, and common compiler abstractions in `compiler_types.h` and `compiler.h`.

## Risks
Feature detection drift can cause functions that must avoid instrumentation to be instrumented anyway. Incorrect asm constraints can break architecture code generation. Version-sensitive definitions like `CC_HAS_TYPEOF_UNQUAL` must match actual compiler behavior, not just version numbering.

## Test/Build Signals
Clang builds with KASAN, HWASAN, KCSAN, KMSAN, KCOV, shadow call stack, and `CONFIG_ARCH_USE_BUILTIN_BSWAP` provide coverage. Warnings from diagnostic pragmas or failures in inline assembly constraints are the main build-time signals.
