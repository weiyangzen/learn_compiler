# Research: sources/linux/tools/include/nolibc/compiler.h

## Purpose

`compiler.h` centralizes compiler feature detection and attributes used by nolibc. It lets architecture and runtime headers express entrypoint, stack-protector, fallthrough, static-assert, and sanitizer behavior portably across GCC and Clang.

## Important APIs and Data Structures

Important macros include `__nolibc_has_attribute()`, `__nolibc_has_feature()`, `__nolibc_aligned()`, `__nolibc_aligned_as()`, `__nolibc_entrypoint`, `__nolibc_entrypoint_epilogue()`, `_NOLIBC_STACKPROTECTOR`, `__no_stack_protector`, `__nolibc_fallthrough`, `__nolibc_static_assert()`, `_NOLIBC_OPTIMIZER_HIDE_VAR()`, and `__nolibc_no_sanitize_undefined`.

## Control Flow

All behavior is selected at preprocessing time. The header checks compiler feature probes and version macros, then chooses attribute-backed definitions or safe fallbacks.

## Dependencies

The file is self-contained and depends only on compiler predefined macros such as `__has_attribute`, `__GNUC__`, `__clang__`, and stack-protector feature defines.

## Integration Points

Architecture entrypoints, `crt.h`, stack protector initialization, directory alignment, and code that needs static assertions or sanitizer suppression all consume this header.

## Risks

Misdetecting attribute support can break startup code, especially on compilers without `naked` support. Stack-protector detection must match compiler flags so `stackprotector.h` provides the required symbols only when needed.

## Test and Build Signals

Signals include GCC and Clang nolibc builds with and without stack protector, freestanding static builds, sanitizer-enabled builds, and successful compilation on compilers with older attribute support.
