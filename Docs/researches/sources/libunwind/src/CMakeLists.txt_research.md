# Research: sources/libunwind/src/CMakeLists.txt

## Purpose
This CMake file declares how the libunwind `src/` subtree is built under the CMake-based build, including arch-specific source selection, optional libraries, and target-local compile definitions.

## Important APIs/Data Structures
- CMake variables such as `libunwind_ptrace_la_SOURCES`, `libunwind_coredump_la_SOURCES`, and architecture source lists are the main data structures.
- `TARGET_ARM` and `TARGET_AARCH64` conditionals add compile definitions and include directories that those ports require.
- The file also describes source membership for optional ptrace, coredump, setjmp, and per-architecture libraries.

## Control Flow
The script starts by establishing include directories, applies architecture-specific definitions, declares large source lists for common and optional components, and then assembles those lists into the actual library targets created elsewhere in the build. The logic is mostly declarative, but the early architecture conditionals materially affect how ARM and AArch64 sources compile.

## Dependencies
- Depends on CMake, the configured architecture-selection variables, and the presence of the listed source files.
- Must stay aligned with `src/Makefile.am` so the two build systems describe the same library contents.

## Integration Points
- This file is the CMake-side integration point for every listed ARM and AArch64 source in this work item.
- The added `-Dasm=__asm__` and ARM-specific include-directory tweak explain why some architecture files compile successfully under C99.

## Risks
- The source lists are long and architecture-specific, so drift against `Makefile.am` is a real maintenance risk.
- Conditional compile definitions can hide port-specific assumptions that are easy to miss when adding new files or refactoring headers.
- The listed source is 365 lines long, so review effort should be scaled to a relatively large implementation surface.

## Test/Build Signals
The build system itself is the signal here: successful CMake configuration and compilation of the selected architecture targets are the primary checks.
