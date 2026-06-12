# Research: sources/linux/arch/x86/mm/pat/memtype.h

## Purpose
This header defines the shared in-memory representation and helper surface for PAT memtype tracking. It is the contract between the PAT policy code in `memtype.c` and the interval-tree implementation in `memtype_interval.c`.

## Important APIs/data structures
- `struct memtype` stores `start`, `end`, `subtree_max_end`, `type`, and the rb-tree node.
- `cattr_name()` converts `enum page_cache_mode` values into human-readable names used in logs and debug output.
- `dprintk()` gates PAT debug logging behind `pat_debug_enable`.
- Conditional declarations or inline stubs exist for `memtype_check_insert()`, `memtype_erase()`, `memtype_lookup()`, and `memtype_copy_nth_element()`.

## Control flow
- In PAT-enabled builds, callers link against real functions from `memtype_interval.c`.
- In PAT-disabled builds, the inline stubs return harmless defaults, allowing `memtype.c` to compile while effectively disabling interval-tree tracking.

## Dependencies
- Depends on `enum page_cache_mode` definitions from the wider x86 memory-attribute layer.
- Exposes `struct rb_node` usage to the interval-tree implementation.

## Integration points
- `memtype.c` uses the structure definition, `cattr_name()`, and the conditional function surface declared here.
- `memtype_interval.c` implements the real tracking behavior behind the declarations.
- `pat/Makefile` determines whether the real implementation is linked in.

## Risks
- The PAT-disabled inline stubs can hide missing integration if callers assume real tracking exists.
- Any mismatch between `struct memtype` layout and the interval-tree macros in `memtype_interval.c` would break tree logic.

## Test/build signals
- Build signal is successful compilation both with and without `CONFIG_X86_PAT`.
- Runtime debug output naming depends on `cattr_name()` staying synchronized with page-cache mode definitions.
