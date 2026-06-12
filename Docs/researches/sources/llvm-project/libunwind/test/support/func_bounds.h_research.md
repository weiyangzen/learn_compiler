# Research: sources/llvm-project/libunwind/test/support/func_bounds.h

## Purpose

`func_bounds.h` provides test macros for obtaining the linker-defined address range of a specific function section. Tests use it to stop unwinding once a known function frame is reached without relying on platform-dependent frame counts.

## Important APIs and Data Structures

The macros are `FUNC_BOUNDS_DECL(name)`, `FUNC_ATTR(name)`, `FUNC_START(name)`, and `FUNC_END(name)`. Apple uses `section$start$__TEXT$__name` and `section$end$__TEXT$__name`; other targets use ELF-style `__start_name` and `__stop_name`.

## Control Flow

The header has no runtime control flow. Preprocessor branches choose Mach-O or non-Mach-O symbol spellings and section attributes.

## Dependencies

It depends on linker support for section boundary symbols. It avoids `dladdr` because musl may provide no useful result for statically linked programs.

## Integration Points

It is included by several libunwind tests, including forced unwind, signal unwind, leaf-function unwind, and floating-register tests.

## Risks

Section naming must remain valid C identifier syntax on ELF. Mach-O symbols are bound with `__asm` to avoid Darwin user-label prefixes. Linker garbage collection or section merging could affect boundaries if tests are changed.

## Test and Build Signals

Passing users of the helper compile, link, and detect their annotated `main_func` ranges. Undefined start/stop symbols indicate linker or section-name incompatibility.
