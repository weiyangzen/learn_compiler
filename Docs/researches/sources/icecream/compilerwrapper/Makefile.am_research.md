# Research: sources/icecream/compilerwrapper/Makefile.am

## Purpose
This Automake fragment defines how the small `compilerwrapper` helper binary is built and where it is installed. Its role is packaging metadata rather than runtime logic.

## Important APIs/Data Structures
The file declares `pkglibexec_PROGRAMS = compilerwrapper`, which installs the binary into the package’s libexec area, and `compilerwrapper_SOURCES = compilerwrapper.cpp`, which specifies the one-source translation unit.

## Control Flow
There is no runtime control flow. During build generation, Automake expands these variables into rules that compile `compilerwrapper.cpp` and install the resulting executable in `$(pkglibexecdir)`.

## Dependencies
This file depends on the broader autotools setup in `configure.ac`, especially the later expansion of `PKGLIBEXECDIR` and generation of the `compilerwrapper/Makefile`. It also implicitly depends on a working C++ compiler toolchain because the target source is C++.

## Integration Points
`client/icecc-create-env.in` refers to `@PKGLIBEXECDIR@/compilerwrapper` when assembling Clang-capable environments for older remotes. That makes this build fragment part of the environment-packaging path even though it contains no code itself.

## Risks
The fragment is intentionally tiny, so the main risk is configuration drift: if install paths or package-libexec naming change elsewhere, the hardcoded assumption in the packaging script can break. Because the wrapper is only needed for a compatibility case, build breakage might go unnoticed until distributed Clang builds hit old remotes.

## Test/Build Signals
The main build signal is simply whether Automake generates and builds the `compilerwrapper` target. There are no custom tests or conditionals here, so failures surface as straightforward missing-target or compile errors.
