# Research: sources/linux/include/asm-generic/pgtable_uffd.h

## Purpose
Provides generic userfaultfd write-protect PTE/PMD helpers and fallback no-op definitions.

## Important APIs/Data Structures
- Inline functions: `pgtable_supports_uffd_wp`, `pte_uffd_wp`, `pmd_uffd_wp`, `pte_mkuffd_wp`, `pmd_mkuffd_wp`, `pte_clear_uffd_wp`, `pmd_clear_uffd_wp`, `pte_swp_mkuffd_wp`, `pte_swp_uffd_wp`, `pte_swp_clear_uffd_wp`, `pmd_swp_mkuffd_wp`, `pmd_swp_uffd_wp`, `pmd_swp_clear_uffd_wp`.
- Macros and aliases: `pgtable_supports_uffd_wp()`.

## Control Flow
Callers enter through the inline helpers (`pgtable_supports_uffd_wp()`, `pte_uffd_wp()`, `pmd_uffd_wp()`, `pte_mkuffd_wp()`, `pmd_mkuffd_wp()`, `pte_clear_uffd_wp()`, `pmd_clear_uffd_wp()`, `pte_swp_mkuffd_wp()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_HAVE_ARCH_USERFAULTFD_WP`, `CONFIG_PTE_MARKER_UFFD_WP`. Architecture-provided symbols can short-circuit defaults through guards such as `CONFIG_HAVE_ARCH_USERFAULTFD_WP`, `pgtable_supports_uffd_wp`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_HAVE_ARCH_USERFAULTFD_WP`, `CONFIG_PTE_MARKER_UFFD_WP`.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HAVE_ARCH_USERFAULTFD_WP`, `CONFIG_PTE_MARKER_UFFD_WP`.
- MM selftests, hugepage/userfaultfd tests, and boot-time page-table initialization exercise the relevant paths.
