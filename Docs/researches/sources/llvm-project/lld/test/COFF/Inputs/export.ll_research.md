# Research: sources/llvm-project/lld/test/COFF/Inputs/export.ll

## Purpose
Supplies an IR object with a DLL startup function, two ordinary functions, and one `dllexport` function.

## Important APIs/Data Structures
Defines `_DllMainCRTStartup`, `exportfn1`, `exportfn2`, and `dllexport exportfn3`.

## Control Flow
Compilation emits symbols and export directives/attributes; linker tests combine explicit and attribute-driven exports.

## Dependencies
Depends on LLVM IR and COFF `dllexport` lowering.

## Integration Points
Used by COFF export tests and may pair with YAML export fixtures.

## Risks
Changing `dllexport` placement changes export-table expectations. Startup symbol name is needed for DLL-style links.

## Test/Build Signals
Signals include IR compilation and export-table checks.
