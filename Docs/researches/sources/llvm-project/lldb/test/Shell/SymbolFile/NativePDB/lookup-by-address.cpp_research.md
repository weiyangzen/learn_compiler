# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/lookup-by-address.cpp

## Purpose
Checks address-based symbol lookup for a NativePDB-backed executable at a fixed image base.

## Important APIs/Data Structures
Defines only `main(int,char**)`. The tested interface is LLDB `image lookup -a 0x401000` against an executable linked at base `0x400000`.

## Control Flow
The source is compiled with `clang_cl -Z7 -GR-`, linked with a PDB and fixed base, and LLDB performs a single address lookup after target creation. FileCheck uses the `ADDRESS` prefix in the source.

## Dependencies
Requires `lld`, `x86`, `clang_cl`, `lld-link`, LLDB, and FileCheck. It depends on a stable entry address produced by the linker options.

## Integration Points
Covers LLDB address-to-symbol and address-to-line lookup through NativePDB debug information.

## Risks
Any change to code layout, entry thunk generation, or base address will change the queried address. The test is intentionally small to make that mapping stable.

## Test/Build Signals
Passing means `image lookup` maps `0x401000` into the expected `main` symbol/source context. Local directives include: // REQUIRES: lld, x86; // RUN: %clang_cl --target=x86_64-windows-msvc -Od -Z7 -GR- -c /Fo%t.obj -- %s; // RUN: lld-link -debug:full -nodefaultlib -entry:main %t.obj -base:0x400000 -out:%t.exe -pdb:%t.pdb; // RUN: %lldb -O "target create %t.exe" -o "image lookup -a 0x401000" -o "exit" | FileCheck %s --check-prefix=ADDRESS
