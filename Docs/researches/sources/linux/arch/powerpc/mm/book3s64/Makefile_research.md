# Research: sources/linux/arch/powerpc/mm/book3s64/Makefile

## Purpose
Kbuild file for 64-bit Book3S MMU support. It assembles the common context/page-table infrastructure and then conditionally includes hash-MMU, radix-MMU, hugepage, IOMMU, and protection-key support.

## Important APIs/Data Structures
Important entries are the base `obj-y` list, the `CONFIG_PPC_64S_HASH_MMU` block that adds `hash_4k.o` and related helpers, the `CONFIG_PPC_RADIX_MMU` object lists, and the KASAN/KCOV sanitization disables for real-mode or fault-path-sensitive files.

## Control Flow
Build selection first includes always-needed context/page-table/trace files. Hash-MMU builds add hash helpers and page-size-specific implementations such as `hash_4k.o`; radix builds add radix page-table and TLB code; other options pull in hugepage, IOMMU, or pkey support.

## Dependencies
Depends on many 64-bit PowerPC config symbols, especially `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_PPC_4K_PAGES`, `CONFIG_PPC_RADIX_MMU`, and `CONFIG_HUGETLB_PAGE`.

## Integration Points
This file is the build-time integration point that makes `hash_4k.c` relevant only in PPC64 hash-MMU + 4K-page configurations.

## Risks
The biggest risk is configuration drift around mutually exclusive MMU backends and page-size-specific code. The sanitizer exclusions are also correctness-sensitive because some of these objects run in real mode or delicate fault paths.

## Test/Build Signals
Strong build signal from the conditional object lists and the explicit `KASAN_SANITIZE_*` / `KCOV_INSTRUMENT_*` directives. No test rules are defined here.
