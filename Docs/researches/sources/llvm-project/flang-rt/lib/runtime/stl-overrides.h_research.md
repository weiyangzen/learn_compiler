# Research: sources/llvm-project/flang-rt/lib/runtime/stl-overrides.h

## Purpose

`stl-overrides.h` is a pre-included configuration header for C++ standard library behavior in the Flang runtime build. It avoids unwanted dependencies on libstdc++ and libc++ abort/exception support symbols.

## Important APIs/Data Structures

- `_GLIBCXX_THROW_OR_ABORT(_EXC)` is redefined to `__builtin_abort()`.
- `_LIBCPP_VERBOSE_ABORT(...)` is defined to call `flang_rt_verbose_abort`.
- `flang_rt_verbose_abort(char const *format, ...)` is declared with a printf-format attribute.
- The file has no C++ classes or runtime data structures.

## Control Flow

This header must be included before any C++ standard library header. Its macros alter later STL header definitions so exceptional or verbose-abort paths abort directly or call the runtime-provided abort function.

## Dependencies

- It relies on libstdc++ and libc++ implementation macros, especially `_GLIBCXX_THROW_OR_ABORT` and `_LIBCPP_VERBOSE_ABORT`.
- `stl-overrides.cpp` provides the declared `flang_rt_verbose_abort` symbol.
- The build system is responsible for injecting this header via `-include`.

## Integration Points

- Every runtime translation unit that includes STL headers receives these macro definitions first.
- The libstdc++ override avoids references to `std::exception` methods that could force linking against an incompatible libstdc++ shared library.
- The libc++ override redirects verbose abort behavior into the Flang runtime library.

## Risks

- Redefining libstdc++ internals is explicitly unsupported by upstream maintainers; future libstdc++ changes may break the override.
- The header must remain pre-included before standard headers. Including it later may be ineffective.
- Direct abort paths skip Fortran runtime cleanup and image notification machinery.
- The macro behavior is implementation-specific and may not apply to all standard library vendors.

## Test/Build Signals

- Build/link tests should verify no unwanted dependency on libc++'s verbose abort symbol or libstdc++ exception method symbols.
- Warnings from macro redefinition or missing printf-format checking are useful early signals of standard library incompatibility.
- Runtime tests should treat abort behavior as process-level termination and isolate it in subprocesses.
