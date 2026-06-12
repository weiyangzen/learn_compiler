# Research: sources/gcc/zlib/win32/DLL_FAQ.txt

## Purpose
This document defines the intended contract, compatibility story, and redistribution policy for the official Windows shared build `ZLIB1.DLL`. It is not build logic itself, but it explains why the Windows DLL looks the way it does and what counts as an official versus private variant.

## Important APIs/Data Structures
The main “interfaces” here are ABI rules rather than code symbols: exported names are derived from `zlib.h` and `zlib.def`, exported by undecorated name rather than ordinal, use the C calling convention, and link against `MSVCRT.DLL`. The text also discusses alternate conventions (`ZLIB_WINAPI`, `STDCALL`) and alternate naming for nonstandard DLLs such as `ZLIBWAPI.DLL`.

## Control Flow
The document is structured as a sequential FAQ. It starts by defining what `ZLIB1.DLL` is, then explains the rename from older `ZLIB.DLL`, compatibility with older binaries, rationale for name-based exports, calling-convention choices, Visual Basic/.NET guidance, CRT-linking requirements, why `MSVCRT.DLL` was chosen, and the restrictions on unofficial/private DLL builds and added functionality.

## Dependencies
The FAQ depends conceptually on `win32/zlib.def`, `zlib.h`, and the Windows build makefiles that are expected to produce the official ABI. It also assumes Windows loader/CRT behavior and references the existence of test executables bundled with the official binary distribution.

## Integration Points
This document is the policy layer for the Windows port. It connects the concrete export list in `win32/zlib.def`, the compiler flags/macros in `zconf.h`, and the produced `zlib1.dll` artifact to consumer expectations around calling convention, CRT compatibility, and redistribution.

## Risks
Because it is explanatory rather than executable, the main risk is divergence between the documented ABI rules and the actual build products. It also reflects historical Windows/CRT assumptions that may be outdated for modern toolchains, but within this source tree it still documents the intended compatibility boundary that build files should honor.

## Test/Build Signals
The document explicitly says official prebuilt archives should include test programs that run successfully against the bundled `ZLIB1.DLL`. In practice, matching this FAQ means producing a DLL that links and runs with the `example_d.exe` and `minigzip_d.exe` validation binaries described elsewhere in the Windows packaging docs.
