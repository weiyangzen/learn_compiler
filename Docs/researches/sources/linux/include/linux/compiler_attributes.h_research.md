# Research: sources/linux/include/linux/compiler_attributes.h

## Purpose
Defines compiler-agnostic names for common C attributes used by the kernel. It keeps unconditional attribute spelling in one place, using `__has_attribute` fallback checks for optional compiler support.

## Important APIs/Data Structures
The header defines macros such as `__alias`, `__aligned`, `__alloc_size__`, `__always_inline`, `__assume_aligned`, `__cleanup`, `__attribute_const__`, `__copy`, `__diagnose_as`, `__designated_init`, `__compiletime_error`, `__visible`, `__printf`, `__scanf`, `__gnu_inline`, `__malloc`, `__mode`, `__no_caller_saved_registers`, `__noclone`, `fallthrough`, `__flatten`, `noinline`, `__nonstring`, `__no_profile`, `__noreturn`, `__no_stack_protector`, `__overloadable`, `__packed`, `__pass_object_size`, `__pass_dynamic_object_size`, `__pure`, `__section`, `__uninitialized`, `__maybe_unused`, `__used`, `__always_used`, `__must_check`, `__compiletime_warning`, `__disable_sanitizer_instrumentation`, `__weak`, and `__fix_address`.

## Control Flow
There is no runtime flow. The preprocessor maps kernel attribute names either to compiler attributes or empty fallbacks, depending on compiler support.

## Dependencies
The file assumes `__has_attribute` is available or defined earlier by the compiler abstraction. It intentionally avoids direct GCC version checks and complex config logic, leaving those to compiler-specific headers.

## Integration Points
Every subsystem that annotates allocation, formatting, packing, section placement, inlining, no-return behavior, or warning requirements consumes these definitions through `compiler_types.h`.

## Risks
Incorrect fallbacks can silently drop diagnostics or instrumentation guarantees. Attributes such as `__packed`, `__section`, `__noreturn`, and `__must_check` influence ABI, linker layout, and control-flow analysis. Adding config-sensitive attributes here would violate the file's purpose and make compiler behavior harder to reason about.

## Test/Build Signals
Build with GCC and Clang at supported versions and enable high warning levels. Unknown attribute warnings, format-check regressions, packed layout changes, or missing must-check diagnostics are the primary signals.
