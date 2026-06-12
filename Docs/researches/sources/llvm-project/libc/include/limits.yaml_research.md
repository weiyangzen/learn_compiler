# Research: sources/llvm-project/libc/include/limits.yaml

## Purpose

`sources/llvm-project/libc/include/limits.yaml` is an HdrGen specification for public `limits.h`. It records which standards-facing declarations should appear in the generated header and points each exposed item at its owning macro or type header.

## Important APIs and Data Structures

The listed public surface is `CHAR_BIT`, `MB_LEN_MAX`, `CHAR_WIDTH`, `SCHAR_WIDTH`, `UCHAR_WIDTH`, `SHRT_WIDTH`, `USHRT_WIDTH`, `INT_WIDTH`, `UINT_WIDTH`, `LONG_WIDTH`, `ULONG_WIDTH`, `LLONG_WIDTH`, `ULLONG_WIDTH`, `BOOL_WIDTH`, `SCHAR_MAX`, `UCHAR_MAX`, `CHAR_MAX`, `SHRT_MAX`, and 23 more. Macro declarations are routed through their `macro_header` entries, while empty `types`, `enums`, `objects`, and `functions` sections mean this spec contributes no direct type or function declarations.

## Control Flow

During header generation, the YAML is read as declarative input: the generator selects the template for the named header, emits macro includes for each listed macro, and leaves the other declaration categories empty unless later entries are added.

## Dependencies

It depends on the referenced macro/type headers from the same libc include tree, especially `limits-macros.h`.

## Integration Points

The generated `limits.h` is consumed by libc users and by other generated headers that need the same public limits or link declarations.

## Risks

A wrong macro owner or missing declaration silently produces an incomplete public header. Because the file is declarative, compatibility problems usually surface only when HdrGen output is compiled or compared against expected public APIs.

## Test/Build Signals

Build signals are successful HdrGen processing and compilation of the generated `limits.h`. Test signals include include-order checks, macro visibility checks, and ABI/API tests for the listed declarations.
