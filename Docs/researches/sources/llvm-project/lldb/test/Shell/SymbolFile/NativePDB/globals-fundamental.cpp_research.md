# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/globals-fundamental.cpp

## Purpose
A NativePDB shell test that verifies LLDB can materialize and display global variables for fundamental C++ scalar, pointer, reference, array, and const/static storage cases from CodeView/PDB debug information.

## Important APIs/Data Structures
The important data surface is a dense set of global variables such as booleans, character widths, signed and unsigned integer extrema, floating-point values, pointer forms, arrays, and static constants. The executable entry point is `main`, while the assertions use `target variable` commands sourced from `Inputs/globals-fundamental.lldbinit`.

## Control Flow
The RUN lines compile with `clang_cl -Od -Z7`, preserve static constants with `-fkeep-static-consts`, link a PDB with `lld-link`, then start LLDB and execute the command script. FileCheck validates each value and printed type in sequence, so the test flows from PDB type decoding to global variable lookup and expression formatting.

## Dependencies
Requires `lld` and `x86`, `clang_cl`, `lld-link`, LLDB, FileCheck, and the companion LLDB command file. It depends on Windows MSVC CodeView type records emitted by `-Z7` and a full debug PDB from the linker.

## Integration Points
Integrates the NativePDB symbol reader with LLDB target-variable lookup, clang AST type reconstruction, global storage address resolution, and value-object formatting for fundamental types.

## Risks
The test is brittle to target ABI sizes, signedness display rules, character escaping, and any change in LLDB value formatting. Missing static constants, incorrect CodeView type translation, or wrong global address mapping will produce many ordered FileCheck failures.

## Test/Build Signals
The file has hundreds of CHECK lines and builds only under the listed Windows/x86 PDB toolchain. Passing means the command script can query all expected globals and LLDB prints the expected type/value pairs. Local directives include: // REQUIRES: lld, x86; // RUN: %clang_cl --target=x86_64-windows-msvc -Od -Z7 \; // RUN:   -Xclang -fkeep-static-consts -c /Fo%t.obj -- %s; // RUN: lld-link -debug:full -nodefaultlib -entry:main %t.obj -out:%t.exe -pdb:%t.pdb; // RUN: %lldb -f %t.exe -s \; plus 1 more directive(s). The file contains 624 CHECK-related assertion line(s).
