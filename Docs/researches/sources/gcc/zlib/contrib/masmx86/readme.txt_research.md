# Research: sources/gcc/zlib/contrib/masmx86/readme.txt

## Purpose
- This readme documents the 32-bit x86 MASM acceleration directory for zlib's `longest_match()` and `inflate_fast()` replacements.
- It serves as the operator-facing summary of what the assembly files do and how to plug them into Windows builds.

## Important APIs/Data Structures
- The named accelerated routines are `longest_match()` from `match686.asm` and `inflate_fast()` from `inffas32.asm`.
- The practical interface is through object-file names and compiler defines: `match686.obj`, `inffas32.obj`, `ASMV`, and `ASMINF`.

## Control Flow
- The document first summarizes the directory contents, then gives generic assembly/object-copy instructions, and finally lists separate build invocations for Microsoft and Borland toolchains.
- Unlike code files, its flow is procedural documentation rather than executable control logic.

## Dependencies
- It assumes MASM or TASM, a Windows-oriented zlib build, and the corresponding `win32/Makefile.msc` or `win32/Makefile.bor` entry points in the parent zlib tree.
- The instructions rely on pre-existing zlib makefiles honoring the `OBJA` or `OBJPA` variables to inject the optimized objects.

## Integration Points
- The main integration point is the explicit make command lines that pass `-DASMV -DASMINF` and the object lists into zlib's Windows makefiles.
- By presenting downloadable prebuilt objects as an option, the document makes these optimizations an optional layer rather than a required source build step.

## Risks
- The guidance targets legacy Windows toolchains, so parts of it are archival and may need translation for modern Visual Studio environments.
- The document does not discuss compatibility checks between object files and zlib versions, leaving users exposed to the same structure-offset risks described in the assembly sources.

## Test/Build Signals
- The clearest build signals are the two example make invocations for Microsoft C/MASM and Borland C/TASM.
- No tests are described here; the intended verification is successful assembly/linking followed by standard zlib compression and decompression behavior.
