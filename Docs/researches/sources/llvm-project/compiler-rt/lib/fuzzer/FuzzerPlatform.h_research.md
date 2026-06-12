# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerPlatform.h

## Purpose

`FuzzerPlatform.h` provides platform and compiler feature detection macros for libFuzzer. It selects OS-specific compilation branches and defines attributes for visibility, alignment, sanitizer suppression, target features, TLS models, and inlining.

## Important APIs and Data Structures

- Platform macros: `LIBFUZZER_APPLE`, `LIBFUZZER_FUCHSIA`, `LIBFUZZER_LINUX`, `LIBFUZZER_NETBSD`, `LIBFUZZER_FREEBSD`, `LIBFUZZER_WINDOWS`, `LIBFUZZER_EMSCRIPTEN`, and `LIBFUZZER_POSIX`.
- Compiler macro: `LIBFUZZER_MSVC`.
- Attribute macros: `ATTRIBUTE_TARGET_POPCNT`, `ATTRIBUTE_NO_SANITIZE_MEMORY`, `ATTRIBUTE_NO_SANITIZE_ADDRESS`, `ATTRIBUTE_NO_SANITIZE_ALL`, `ATTRIBUTE_ALIGNED`, `ATTRIBUTE_INTERFACE`, `ATTRIBUTES_INTERFACE_TLS_INITIAL_EXEC`, `ATTRIBUTE_NOINLINE`, and `ALWAYS_INLINE`.

## Control Flow

Preprocessor conditionals map predefined compiler macros such as `__linux__`, `__APPLE__`, `_WIN32`, and `__Fuchsia__` to exactly one supported platform. Unsupported platforms fail at compile time. Attribute macros then specialize for Windows/MSVC versus Clang/GNU-style attributes.

## Dependencies

The header has no project includes. It depends on compiler predefined macros and `__has_attribute`/`__has_feature` availability.

## Integration Points

Every platform-specific `.cpp` file gates compilation on these macros. Public and sanitizer callback symbols use `ATTRIBUTE_INTERFACE`; coverage and value-profile hot paths use sanitizer-suppression and `popcnt` target attributes.

## Risks

Incorrect platform detection can compile the wrong backend or omit required symbols. Attribute behavior differs across compilers, especially MSVC versus Clang. The Windows TLS workaround for `__sancov_lowest_stack` intentionally avoids exporting unavailable stack-depth instrumentation.

## Test and Build Signals

Signals include successful builds on Linux, Apple, FreeBSD/NetBSD, Windows, Fuchsia, and Emscripten configurations, correct symbol visibility for sanitizer callbacks, and no compiler warnings for unsupported attributes.
