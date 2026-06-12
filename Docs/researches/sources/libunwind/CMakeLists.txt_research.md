# Research: sources/libunwind/CMakeLists.txt

## Purpose
This CMake file provides a Windows-focused build entry point for `libunwind`. It is intentionally narrower than the autotools build and is designed around Visual Studio remote-unwind builds driven by an external `TARGET` environment variable.

## Important APIs/Data Structures
- Project setup: `project(libunwind)`, `cmake_minimum_required`, `set(CMAKE_C_STANDARD 11)`.
- Target selection via `$ENV{TARGET}` mapping to `arch` and architecture macros.
- Feature probes: `CheckCSourceCompiles`, `CheckIncludeFiles`.
- Generated headers: `config.h`, `libunwind-common.h`, `libunwind.h`, `tdep/libunwind_i.h`.

## Control Flow
- The file first maps a small set of Linux target triples to internal architecture flags and preprocessor definitions.
- It then hard-fails for unsupported targets or non-Visual-Studio generators.
- Under MSVC, it enables C/C++ mode flags, remote include directories, warning suppressions, `UNW_REMOTE_ONLY`, and compatibility shims for missing `stdalign.h`, `stdatomic.h`, and `_Thread_local`.
- After configuring generated headers, it delegates actual library construction to `src/`.

## Dependencies
- CMake 3.16.1+, Visual Studio generators, and the Windows remote include tree.
- The generated headers depend on templates under `include/`.

## Integration Points
- Consumed by `CI-win.yml`.
- Parallel build system to `configure.ac`/`Makefile.am`, but only for the remote Windows scenario.
- Defines build-time macros that many architecture and remote headers depend on.

## Risks
- Narrow target support means the file can drift from the broader autotools configuration.
- `TARGET` is mandatory and externally supplied; a typo causes a fatal configure error.
- The build forces `UNW_REMOTE_ONLY`, so local-unwind behavior is not exercised here.

## Test/Build Signals
- Signals are CMake configure success, generated header emission, and successful compilation under MSVC.
- Explicit `message(FATAL_ERROR ...)` calls make unsupported environments fail fast.
