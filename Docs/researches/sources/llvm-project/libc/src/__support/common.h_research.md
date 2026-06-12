# Research: sources/llvm-project/libc/src/__support/common.h

## Purpose
Centralizes libc namespace, symbol export, and public function/variable implementation macros. It is the bridge between internal C++ definitions and externally visible C ABI names.

## Important APIs/Data Structures
- `LLVM_LIBC_FUNCTION(...)` expands to either a direct function definition or public-packaging alias machinery.
- `LLVM_LIBC_VARIABLE(type, name)` similarly wraps exported variable definitions.
- `LLVM_LIBC_ATTR(name)` allows per-symbol attributes through `LLVM_LIBC_FUNCTION_ATTR_<name>` extension macros.

## Control Flow
- The header errors out unless `LIBC_NAMESPACE` is already defined.
- Macro dispatch uses variadic selector helpers to support 3-argument and 4-argument `LLVM_LIBC_FUNCTION` forms.
- Public packaging chooses GNU aliasing on non-Apple, asm symbol renaming on Apple, and direct definitions otherwise.

## Dependencies
- Includes attribute/config macros and compiler/architecture property headers.
- The alias path intentionally excludes MSVC and has Apple-specific symbol spelling.

## Integration Points
- Nearly every libc implementation file relies on this header to define functions in a hidden C++ namespace while exporting C symbols.
- Packaging configuration macros such as `LIBC_COPT_PUBLIC_PACKAGING` and `LLVM_LIBC_FUNCTION_ATTR` change ABI-level output.

## Risks
- Macro misuse can silently alter symbol names or visibility, so changes have wide ABI impact.
- The attribute-extension convention requires function-specific macros to start with `LLVM_LIBC_EMPTY,`; violating that shape breaks argument extraction.
- Apple and GNU alias branches must stay synchronized with platform linker behavior.

## Test/Build Signals
- Build checks should inspect generated symbols for normal and public-packaging configurations.
- Cross-platform compile signals are important for Apple, non-Apple ELF, and MSVC paths.
