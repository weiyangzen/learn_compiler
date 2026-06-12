# Research: sources/linux/arch/sparc/kernel/adi_64.c

## Purpose
Implements SPARC64 Application Data Integrity (ADI, also called Silicon Secured Memory) capability discovery and per-mm tag-storage management for swapped tagged pages.

## Important APIs/Data Structures
- `struct adi_config adi_state` is the exported global capability/state object.
- `mdesc_adi_init()` probes machine-description nodes and populates `adi_state`.
- Internal helpers such as `find_tag_store()`, `alloc_tag_store()`, and `del_tag_store()` manage `mm->context.tag_store` descriptors and backing tag pages.

## Control Flow
Initialization begins by grabbing the machine description, locating the `cpu` node, scanning `hwcap-list` for `adp`, then reading platform properties `adp-blksz`, `adp-nbits`, and `ue-on-adp`. If capabilities are incomplete or unsupported, ADI is disabled. Runtime tag-storage flow searches an mm-local descriptor table for an address range, allocates descriptor slots and tag backing pages on demand, and maintains per-range usage counts so tag data can survive swap activity.

## Dependencies
Depends on machine-description APIs from `<asm/mdesc.h>`, ADI-specific definitions from `<asm/adi_64.h>`, MMU/page-table definitions, and `struct mm_struct` context fields established elsewhere in the SPARC64 MM code.

## Integration Points
Integrates with SPARC64 VM and swap code through `mm->context.tag_store` and with userspace capability reporting through the globally exported `adi_state` consumed by other arch code. The auxv header in this work item exposes matching user-visible ADI keys.

## Risks
State management is intricate. The code relies on assumptions such as `nbits <= 4` so two ADI tags fit in one byte, and it handles address-range packing, hole finding, overflow/underflow, and lock-protected descriptor allocation. Bugs can lead to lost tag state, swapped-page corruption, or exposing ADI on unsupported platforms.

## Test/Build Signals
Build signal is `adi_64.o` being selected under `CONFIG_SPARC64` in the local Makefile. Runtime signals include successful machine-description parsing on ADI-capable systems and correct tagged-page behavior under swap.
