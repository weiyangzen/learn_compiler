# Research: sources/linux/include/linux/types.h

## Purpose
This header provides core Linux kernel type aliases and small foundational structures shared across most kernel code.

## Important APIs/data structures
- It imports UAPI base types and defines kernel aliases such as `u_char`, `u_short`, `uint`, `ulong`, fixed-width aliases, `sector_t`, `blkcnt_t`, `dma_addr_t`, `phys_addr_t`, `resource_size_t`, and bitwise-tagged types like `gfp_t` and `fmode_t`.
- Atomic and reference initializer macros include `ATOMIC_INIT()` and `RCUREF_INIT()`.
- Core list structures include `struct list_head`, `struct hlist_head`, and `struct hlist_node`.
- Other foundational structures include `struct phys_vec`, `struct ustat`, `struct callback_head`/`rcu_head`, and `struct rcuwait`.
- Function pointer typedefs cover RCU callbacks, swap functions, and comparison functions.

## Control flow
This header does not implement runtime control flow. It supplies type definitions selected by architecture and Kconfig options, such as 32-bit vs 64-bit physical and DMA address sizes.

## Dependencies
It includes `uapi/linux/types.h` and depends on architecture/Kconfig symbols such as `CONFIG_ARCH_DMA_ADDR_T_64BIT`, `CONFIG_PHYS_ADDR_T_64BIT`, `CONFIG_64BIT`, and legacy ustat options.

## Integration points
It is a foundational include for kernel collections, RCU callbacks, wait helpers, block addressing, DMA, physical-resource descriptions, GFP/slab flags, and typed file modes.

## Risks
Changing these aliases or structures has tree-wide ABI/API impact. Width differences across architectures can expose truncation bugs. Bitwise-tagged types rely on sparse/compiler checking to catch misuse.

## Test/build signals
Signals include all-architecture compile coverage, sparse/type-checker cleanliness for bitwise types, correct structure layout assumptions, and successful builds of list, RCU, DMA, block, and memory-management users.
