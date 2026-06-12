# Research: sources/llvm-project/libc/src/__support/macros/attributes.h

## Purpose
Defines portable attribute, constexpr, thread-local, constinit, vector, and sanitizer-related macros used throughout libc.

## Important APIs/Data Structures
- `LIBC_INLINE`, `LIBC_INLINE_VAR`, `LIBC_INLINE_ASM`, and `LIBC_UNUSED` standardize common attributes.
- `LIBC_BIT_CAST_CONSTEXPR`, `LIBC_CONSTEXPR*`, and `LIBC_HAS_CONSTANT_EVALUATION` describe constexpr support.
- `LIBC_THREAD_MODE_*`, `LIBC_THREAD_LOCAL`, `LIBC_CONSTINIT`, `LIBC_PREFERED_TYPE`, `LIBC_HAS_VECTOR_TYPE`, and `LIBC_NO_SANITIZE_OOB_ACCESS` expose platform capabilities.

## Control Flow
- Feature macros are derived from compiler identity/version, `__has_builtin`, `__has_attribute`, and libc configuration flags.
- Thread-local behavior is selected by `LIBC_THREAD_MODE` with validation of supported values.
- Sanitizer disabling is emitted only when `no_sanitize` attributes are available.

## Dependencies
- Includes `config.h` and architecture properties.
- Relies on compiler-property macros provided by the config include path.

## Integration Points
- This is a foundational header used by most inline libc support code.
- The macros conditionally enable constexpr implementations and thread-local storage in higher-level headers.

## Risks
- Changing feature-detection thresholds can alter compile-time API availability across the project.
- `LIBC_PREFERED_TYPE` appears misspelled but is the macro spelling in use; introducing a corrected spelling would need compatibility handling.

## Test/Build Signals
- Build matrix should cover Clang, GCC, MSVC, C++17/C++20, sanitizer, and single-thread/external-thread modes.
- Preprocessor tests can validate expected macro values for each compiler configuration.
