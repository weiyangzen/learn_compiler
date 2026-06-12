# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/rust-unique-name.ll

## Purpose
LLVM IR fixture checking NativePDB handling of Rust-style linkage and unique debug names on Windows.

## Important APIs/Data Structures
Defines `mainCRTStartup` and `main` in LLVM IR with debug metadata. The significant data structures are `DISubprogram`, line metadata, and linkage/name attributes rather than C++ declarations.

## Control Flow
The IR is built with `%build --compiler=clang-cl --nodefaultlib`, then `lldb-test symbols` inspects the executable. FileCheck validates the symbol/debug-name output.

## Dependencies
Requires `system-windows`, clang-cl build support, `lldb-test`, and FileCheck. It depends on LLVM IR debug metadata surviving the Windows/PDB build path.

## Integration Points
Connects LLVM IR debug metadata, PDB emission, and LLDB NativePDB symbol display for non-C++ producer naming conventions.

## Risks
Rust unique names and linkage names can be confused with user-facing names. Regressions may show wrong demangled/name fields or drop the function from the compile unit.

## Test/Build Signals
Passing output includes the expected checked symbol information from `lldb-test symbols` for the IR-defined functions. Local directives include: ; REQUIRES: system-windows; ; RUN: %build --compiler=clang-cl --nodefaultlib -o %t.exe -- %s; ; RUN: lldb-test symbols %t.exe | FileCheck %s The file contains 4 CHECK-related assertion line(s).
