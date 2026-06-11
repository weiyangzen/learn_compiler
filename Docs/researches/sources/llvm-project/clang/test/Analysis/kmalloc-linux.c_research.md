# Research: sources/llvm-project/clang/test/Analysis/kmalloc-linux.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/kmalloc-linux.c`
- Purpose: checks `unix.Malloc` modeling of Linux `kmalloc` and FreeBSD-style 3-arg `malloc`, especially zero-initialization flags and leak/free behavior.
- Key configuration: Linux triple, `core` plus `unix.Malloc`, and `-Wno-incompatible-library-redeclaration` to allow kernel-like prototypes.
- Important symbols: `__GFP_ZERO`, `ZERO_SIZE_PTR`, `kmalloc`, `kfree`, and 3-arg `malloc(size, mtp, flags)`.
- Dependencies: analyzer must understand flag-sensitive initialization and special-case freeing `ZERO_SIZE_PTR`.
- Integration role: bridges malloc-checker behavior to non-libc allocators and validates that kernel constants do not trigger false positives.
- Risks/study notes: indeterminate flags are intentionally treated conservatively as potentially uninitialized; constant free checking distinguishes sanctioned sentinel `16` from arbitrary constants.
