# Research: sources/linux/arch/arc/include/asm/page.h

## Purpose
Declares the ARC architecture interface built around `virt_to_pfn`, `MAX_POSSIBLE_PHYSMEM_BITS`, and `PAGE_MASK_PHYS`.

## Important APIs/Data Structures
- Inline or declared helpers such as `virt_to_pfn`: entry points consumed by ARC low-level code.
- Macros/constants such as `MAX_POSSIBLE_PHYSMEM_BITS`, `PAGE_MASK_PHYS`, `clear_page`, `copy_user_page`, `copy_page`, and `__HAVE_ARCH_COPY_USER_HIGHPAGE`: compile-time contract exported by this header.
- Included headers `uapi/asm/page.h`, `asm-generic/memory_model.h`, and `asm-generic/getorder.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_HAS_PAE40`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_HIGHMEM`, and `CONFIG_LINUX_RAM_BASE` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `uapi/asm/page.h`, `asm-generic/memory_model.h`, and `asm-generic/getorder.h`.
- Configuration coupling: `CONFIG_ARC_HAS_PAE40`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_HIGHMEM`, and `CONFIG_LINUX_RAM_BASE`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `virt_to_pfn`, `MAX_POSSIBLE_PHYSMEM_BITS`, `PAGE_MASK_PHYS`, and `clear_page`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_HAS_PAE40`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_HIGHMEM`, and `CONFIG_LINUX_RAM_BASE`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
