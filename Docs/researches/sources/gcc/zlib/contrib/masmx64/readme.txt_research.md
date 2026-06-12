# Research: sources/gcc/zlib/contrib/masmx64/readme.txt

## Purpose
- This readme is the integration note for the 64-bit MASM acceleration files in `contrib/masmx64`.
- It documents what the directory provides, which preprocessor defines are required, and how the assembly objects are expected to be consumed by a zlib build.

## Important APIs/Data Structures
- The documented accelerated functions are `longest_match()` from `gvmat64.asm` and `inflate_fast()` via the `inffas8664.c` plus `inffasx64.asm` pair.
- The build contract is expressed in object names and macros rather than C APIs: `gvmat64.obj`, `inffasx64.obj`, `ASMV`, and `ASMINF`.

## Control Flow
- The document first summarizes which source files implement which optimized routines, then explains how to assemble them and link them into the zlib source tree.
- It finishes with a minimal build recipe centered on `bld_64.bat` and `ml64.exe`, so it acts as an operator guide rather than executable logic.

## Dependencies
- It assumes Microsoft Macro Assembler for x64 (`ml64.exe`) and a Microsoft C/C++ toolchain on AMD64 Windows.
- The workflow depends on the surrounding zlib source tree because the object files are meant to be copied or linked into that build rather than built standalone.

## Integration Points
- The text explicitly says to include `inffas8664.c` in the source tree and link `inffasx64.obj` and `gvmat64.obj`, which is the essential integration point for the optimized path.
- It also references downloadable prebuilt object archives, indicating these files were designed as optional drop-in accelerators instead of mandatory core sources.

## Risks
- The instructions are tied to old Microsoft toolchain names and download locations, so they are partly historical and may not map cleanly to modern build environments.
- Because the readme does not spell out version-compatibility checks beyond the source comments, users can still link incompatible objects into a mismatched zlib tree.

## Test/Build Signals
- The primary build signal is the instruction to run `bld_64.bat` with `ml64.exe` and define `ASMV` and `ASMINF`.
- There are no runtime tests in the document; successful assembly/linking and normal zlib regression coverage are the implied verification path.
