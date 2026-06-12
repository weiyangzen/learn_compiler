# Research: sources/llvm-project/flang-rt/lib/runtime/stl-overrides.cpp

## Purpose

`stl-overrides.cpp` implements `flang_rt_verbose_abort`, the runtime-provided replacement for libc++'s verbose abort hook. The goal is to avoid linking Flang runtime users against a particular C++ standard library symbol while still printing abort diagnostics.

## Important APIs/Data Structures

- `flang_rt_verbose_abort(char const *format, ...)` is a C-style variadic function.
- It formats the message to `stderr` with `std::vfprintf` and then calls `std::abort`.
- There are no persistent data structures or runtime state in this file.

## Control Flow

The function starts a `va_list`, forwards the format and arguments to `stderr`, ends the `va_list`, and aborts the process. It never returns.

## Dependencies

- `<cstdarg>` supplies variadic argument handling.
- `<cstdio>` supplies `std::vfprintf` and `stderr`.
- `<cstdlib>` supplies `std::abort`.
- `stl-overrides.h` declares the function when `_LIBCPP_VERBOSE_ABORT` is redirected to it.

## Integration Points

- The build injects `stl-overrides.h` early with `-include`, causing libc++ verbose abort paths to call this runtime function.
- This implementation is linked into the Flang runtime library so the macro replacement has a concrete symbol.
- The function intentionally does not use higher-level runtime termination APIs because it may be called from STL internals.

## Risks

- Format-string correctness depends on callers matching the declared printf-style signature.
- Diagnostics are limited to raw `stderr`; they do not include source locations, Fortran image callbacks, or I/O flushing.
- If libc++ changes the expected verbose abort hook ABI, the macro and this implementation may need updates.

## Test/Build Signals

- Build tests should confirm the runtime links without depending on `std::__libcpp_verbose_abort`.
- A targeted test can invoke `flang_rt_verbose_abort` in a subprocess and assert nonzero termination plus the formatted `stderr` text.
- Compiler format warnings should remain enabled through the declaration in `stl-overrides.h`.
