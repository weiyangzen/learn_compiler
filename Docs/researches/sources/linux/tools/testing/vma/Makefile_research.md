# Research: sources/linux/tools/testing/vma/Makefile

## Purpose
Builds the userspace VMA test harness and links it with shared kernel compatibility shims.

## Important APIs/Data Structures
Defines VMA test target sources, include paths, compiler flags, and shared make integration for `main.c`, `shared.c`, kernel MM sources, and test files.

## Control Flow
`make` includes shared rules, prepares generated headers, compiles VMA harness sources together with included kernel MM code, and links a userspace executable for VMA tests.

## Dependencies
Depends on `../shared/shared.mk`, VMA local include stubs, and kernel `mm` source files included by `main.c`.

## Integration Points
Connects the VMA userspace harness to the shared data-structure compatibility layer.

## Risks
Relative kernel source includes and generated headers make the build layout-sensitive; incomplete stubs can fail as mm code evolves.

## Test/Build Signals
Successful `make` in `tools/testing/vma` should produce the VMA test binary; runtime results come from included test suites.
