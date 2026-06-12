# Research: sources/gcc/libsanitizer/interception/interception.h

## Purpose
This header provides the cross-platform interception framework used by sanitizer runtimes to wrap or replace libc and OS functions. It hides platform-specific symbol-preemption strategies behind macros and helper declarations.

## Important APIs/data structures
- Type aliases/macros such as `SIZE_T`, `SSIZE_T`, `PTRDIFF_T`, `INTMAX_T`, `UINTMAX_T`, `OFF_T`, and `OFF64_T` standardize function signatures for interceptor definitions.
- Core declaration and definition macros: `DECLARE_REAL`, `DEFINE_REAL`, `DECLARE_REAL_AND_INTERCEPTOR`, `INTERCEPTOR`, `INTERCEPTOR_WITH_SUFFIX`, `DECLARE_WRAPPER`, `REAL`, `WRAP`, and `TRAMPOLINE`.
- macOS-only interposition support uses `interpose_substitution`, `INTERPOSER`, and `INTERPOSER_2`.
- Platform dispatch macros map `INTERCEPT_FUNCTION` and `INTERCEPT_FUNCTION_VER` onto Linux, macOS, Windows, AIX, or Fuchsia backends.
- `__interception::DoesNotSupportStaticLinking()` encodes an ELF-specific guardrail against unsupported static-link scenarios.

## Control flow
The header sets up compile-time control flow by selecting one interception scheme per platform. Linux-like targets use weak aliases and optional trampoline assembly, macOS emits interpose section entries, Windows exports wrapper symbols and defers patching to runtime code, and Fuchsia bypasses general interception entirely. Client interceptor definitions then call `INTERCEPT_FUNCTION(...)` during runtime initialization to populate `REAL(...)` pointers.

## Dependencies
It depends on `sanitizer_common/sanitizer_asm.h`, `sanitizer_common/sanitizer_internal_defs.h`, and the platform-specific headers `interception_linux.h`, `interception_mac.h`, `interception_win.h`, or `interception_aix.h`. On Apple it also depends on `sys/cdefs.h` for Darwin symbol aliases.

## Integration points
This is the primary integration contract between sanitizer runtimes and the lower-level platform interception backends. The listed Linux, macOS, and Windows source files all implement the behavior selected by macros in this header.

## Risks
The macro system is powerful but easy to misuse, especially if declarations appear in namespaces or if overloaded functions are not disambiguated correctly. Platform behavior also differs materially: code that assumes Linux-style runtime interception semantics will not map cleanly to macOS interposition or Fuchsia’s no-general-interception model.

## Test/build signals
The file is heavily commented and includes explicit usage guidance, which is important because most correctness failures here are integration mistakes. In the listed subset, `interception_type_test.cpp` serves as the direct build signal that the standardized types match system expectations.
