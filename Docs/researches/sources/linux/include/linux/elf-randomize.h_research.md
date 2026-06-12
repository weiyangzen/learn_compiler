# Research: sources/linux/include/linux/elf-randomize.h

## Purpose
Declares architecture hooks used by ELF loading to randomize mmap base and program break placement.

## Important APIs/Data Structures
The key APIs are `arch_mmap_rnd()` and `arch_randomize_brk(struct mm_struct *mm)`. When `CONFIG_ARCH_HAS_ELF_RANDOMIZE` is absent, inline defaults return no mmap randomization and the existing `mm->brk`.

## Control Flow
ELF loading asks the architecture for a random mmap offset and randomized brk. If the architecture lacks hooks, the loader falls back to deterministic values. `compat_brk_randomized` is defined conditionally for compatibility-brk behavior.

## Dependencies
Forward-declares `struct mm_struct` and depends on `CONFIG_ARCH_HAS_ELF_RANDOMIZE` and `CONFIG_COMPAT_BRK`.

## Integration Points
Connects binfmt ELF ASLR logic with per-architecture entropy and legacy brk compatibility policy.

## Risks
Default stubs reduce ASLR coverage. Compatibility brk configuration can intentionally preserve old behavior and must be interpreted carefully in security reviews.

## Test/Build Signals
Signals include architecture builds with/without `CONFIG_ARCH_HAS_ELF_RANDOMIZE`, process memory layout variance across execs, and compatibility brk regression tests.
