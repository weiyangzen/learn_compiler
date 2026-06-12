# Research: sources/linux/tools/testing/vma/include/dup.h

## Purpose
Duplicates selected kernel MM type, flag, and helper definitions needed to compile VMA code in userspace.

## Important APIs/Data Structures
Defines many VMA and MM structures such as `vm_area_struct`, `task_struct`, `mm_struct`, `file`, `anon_vma_chain`, flag constants/macros (`VM_READ`, `VM_WRITE`, `VM_NONE`, etc.), and helpers for manipulating VMA flags and converting legacy flags.

## Control Flow
The userspace harness includes this header to provide the data layouts and inline flag operations expected by kernel VMA source files and tests.

## Dependencies
Depends on shared kernel primitive types, maple tree structures, and local VMA stubs.

## Integration Points
Core compatibility header for compiling `mm/vma.c`, `vma_init.c`, and VMA tests outside the kernel.

## Risks
Duplicated definitions can drift from the kernel, causing tests to validate stale layouts or miss real flag interactions.

## Test/Build Signals
Compilation of kernel VMA sources and successful flag/assertion tests validate the duplicated subset.
