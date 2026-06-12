# Research: sources/llvm-project/libc/include/errno.h.def

## Purpose
This `.def` template contributes handwritten preprocessor logic and declarations to the generated `errno.h` public header.

## Important APIs/Data Structures
Important symbols and macros include `defined`, `LLVM_LIBC_ERRNO_H`, `ENOTSUP`, `errno`. The template also contains the `%%public_api()` insertion point for manifest-generated declarations.

## Control Flow
The header generator copies this template, expands public API metadata at `%%public_api()`, and leaves the handwritten preprocessor behavior intact. This file is designed to be included once.

## Dependencies
Direct includes are `__llvm-libc-common.h`, `linux/errno.h`, `llvm-libc-macros/linux/error-number-macros.h`, `sys/errno.h`, `llvm-libc-macros/generic-error-number-macros.h`.

## Integration Points
It is referenced by the matching YAML manifest through `header_template` and by the include CMake target for generated public headers.

## Risks
Template logic is more fragile than pure YAML metadata because macro ordering, undef/redefine behavior, and language-mode conditionals affect every includer.

## Test/Build Signals
Generated-header compilation validates placeholder expansion. For assert/errno-like headers, tests should verify repeated inclusion, macro visibility, and C/C++ language behavior.
