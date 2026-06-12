# Research: sources/linux/arch/loongarch/include/asm/pgtable-bits.h

## Purpose
Defines the LoongArch page-table bit layout, cache attribute encodings, and canonical kernel/user pgprot combinations that the rest of the MM code relies on.

## Important APIs/Data Structures
Notable macros/constants: `_PAGE_VALID_SHIFT`, `_PAGE_ACCESSED_SHIFT`, `_PAGE_DIRTY_SHIFT`, `_PAGE_PLV_SHIFT`, `_CACHE_SHIFT`, `_PAGE_GLOBAL_SHIFT`, `_PAGE_HUGE_SHIFT`, `_PAGE_PRESENT_SHIFT`, `_PAGE_PFN_SHIFT`, `_PAGE_HGLOBAL_SHIFT`. Key entry points: `__pgprot`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `__pgprot`. Behavior changes materially under configuration guards such as `CONFIG_32BIT`, `CONFIG_64BIT`.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax. Important configuration gates are `CONFIG_32BIT`, `CONFIG_64BIT`.

## Integration Points
It integrates tightly with generic MM and fault-handling code, which expects these arch hooks to obey Linux-wide semantics while encoding LoongArch-specific hardware details.

## Risks
MMU bitfield or invalidation mistakes here can create silent corruption, permission bypasses, or stale translations that are difficult to reproduce. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_32BIT`, `CONFIG_64BIT`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
