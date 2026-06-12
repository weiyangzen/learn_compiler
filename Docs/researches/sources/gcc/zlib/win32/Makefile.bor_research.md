# Research: sources/gcc/zlib/win32/Makefile.bor

## Purpose
This makefile builds zlib for Win32 using Borland C++, producing a static library `zlib.lib` plus the `example.exe` and `minigzip.exe` sample programs. It is a compact Windows-specific static-build path without DLL generation.

## Important APIs/Data Structures
Important variables are `CC`, `AS`, `LD`, `AR`, `CFLAGS`, `ZLIB_LIB`, `OBJ1`, `OBJ2`, `OBJP1`, and `OBJP2`. Key targets are `all`, the archive target `$(ZLIB_LIB)`, test binaries, `test`, and `clean`. The long object list is split into two concatenated command fragments specifically to satisfy old Borland/MS-DOS command-line limits.

## Control Flow
Compilation uses suffix rules for `.c.obj` and `.asm.obj`, then the library target deletes any existing archive and rebuilds it in multiple `tlib` invocations using the chunked object lists. The sample executables link against the static library, and the `test` target runs `example` plus a `minigzip` pipeline to verify end-to-end behavior. Cleanup deletes objects, executables, debug symbols, backup files, and `foo.gz`.

## Dependencies
The file depends on Borland toolchain binaries (`bcc32`, `tlib`), a Win32 shell environment where `del` works, and the zlib source/header set listed in the dependency section. It optionally accepts extra preprocessor settings through `LOCAL_ZLIB`.

## Integration Points
This makefile is the Borland-specific build integration for Windows static linking. It compiles the common zlib core and the shared sample programs, so it sits alongside the GCC and MSC makefiles as one of several Windows toolchain entry points.

## Risks
The file only builds a static library, so it does not validate the DLL ABI or export contract described in other Windows docs. Its command-line-length workaround and old Borland assumptions show age and may not map well to newer environments. Since it is manually maintained, the object list must track source-file evolution.

## Test/Build Signals
Expected signals are successful creation of `zlib.lib`, `example.exe`, and `minigzip.exe`, followed by a clean `test` run where `example` exits successfully and the `echo hello world | minigzip | minigzip -d` pipeline round-trips the text.
