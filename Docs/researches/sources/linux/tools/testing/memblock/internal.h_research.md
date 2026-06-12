# Research: sources/linux/tools/testing/memblock/internal.h

## Purpose
Stubs selected `mm/internal.h` kernel internals for user-space compilation of `mm/memblock.c` in the memblock simulator.

## Important APIs/data structures
Defines optional `memblock_debug`, `pr_warn_ratelimited`, `K(x)`, global `mirrored_kernelcore`, empty `struct page`, page conversion stubs that call `BUG()`, no-op `memblock_free_pages()`, `accept_memory()`, `init_deferred_page()`, `__SetPageReserved`, `kasan_reset_tag()`, `__is_kernel()`, declarations for reserved-area helpers, and `for_each_valid_pfn` macros.

## Control flow
Most functions are inline no-ops or deliberate `BUG()` traps for unsupported paths. The only loop macro expands to a simple PFN range loop.

## Dependencies
Assumes kernel-like types and macros such as `PAGE_SHIFT`, `phys_addr_t`, `BUG`, and `bool` are provided through other simulator includes.

## Integration points
Included by the symlinked production `memblock.c` during simulator build, replacing kernel-only internals with host-buildable stand-ins.

## Risks
The file defines `for_each_valid_pfn` twice, which is redundant and could hide drift. Unsupported page conversion functions intentionally abort if production memblock starts using them in simulator-covered paths.

## Test/build signals
Compilation of `make -C tools/testing/memblock` validates that the shim still covers needed internal APIs; runtime sanitizer failures may reveal unsupported paths.
