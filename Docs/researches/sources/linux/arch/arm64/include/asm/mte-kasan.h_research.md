# Research: sources/linux/arch/arm64/include/asm/mte-kasan.h

## Purpose
Provides the arm64 KASAN hardware-tagging helpers that manipulate MTE tag-check override state, read and write allocation tags, and initialize tagged memory ranges efficiently.

## Important APIs/Data Structures
Important interfaces are `system_uses_mte_async_or_asymm_mode()`, `mte_disable_tco()`, `mte_enable_tco()`, `__mte_disable_tco_async()`, `__mte_enable_tco_async()`, `mte_get_ptr_tag()`, `mte_get_mem_tag()`, `mte_get_random_tag()`, `mte_set_mem_tag_range()`, and the low-level helpers around `stg/stzg` and `dc gva/gzva` operations.

## Control Flow
The header first exposes mode predicates for asynchronous or asymmetric tag checking. It then provides TCO toggles so uaccess and nofault paths can suppress tag faults when needed. The main data-path helper, `mte_set_mem_tag_range()`, chooses between STG/STZG loops and DC GVA/GZVA block operations based on the hardware zeroing block size and whether initialization or retagging is requested, balancing correctness and throughput.

## Dependencies
Depends on MTE definitions, compiler helpers, CPU feature checks, and optional `CONFIG_KASAN_HW_TAGS` plus `CONFIG_ARM64_MTE`.

## Integration Points
Consumed by KASAN HW-tags runtime, low-level uaccess helpers, and any arm64 code paths that need to assign or inspect allocation tags in kernel memory.

## Risks
Tag-check override handling is subtle because sync and async modes differ. Incorrect TCO usage can hide real bugs or create spurious faults, while bad range-tagging logic can leave memory partially retagged and undermine KASAN diagnostics.

## Test/Build Signals
Signals are passing KASAN HW-tags tests, expected async/asymmetric fault behavior, and stable tag initialization for freshly allocated or poisoned memory.
