# Research: sources/linux/tools/testing/vma/main.c

## Purpose
Main entry point for userspace VMA tests, compiling selected kernel VMA implementation files and test suites into one executable.

## Important APIs/Data Structures
Defines global `sysctl_max_map_count`, helper `merge_existing()`, `attach_vma()`, and `main()`, and directly includes `mm/vma_init.c`, `mm/vma_exec.c`, `mm/vma.c`, plus test sources.

## Control Flow
`main()` runs VMA test suites after the file has pulled kernel implementation code into the translation unit. Helpers attach newly allocated VMAs to maple-tree-backed mm state and find merge candidates for tests.

## Dependencies
Depends on `shared.h`, local VMA compatibility headers, shared maple tree support, and relative kernel MM/test source files.

## Integration Points
Central integration point between real kernel VMA algorithms and the userspace harness.

## Risks
Direct source inclusion is sensitive to kernel MM dependency changes; helper simplifications may not model all locking and lifecycle behavior.

## Test/Build Signals
Successful build and test-suite exit status indicate the VMA harness can exercise current merge/mmap/VMA logic.
