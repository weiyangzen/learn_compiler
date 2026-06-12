# Research: sources/linux/include/asm-generic/mmu_context.h

## Purpose
Defines generic MMU context switch, activate, deactivate, and ASID lifecycle defaults.

## Important APIs/Data Structures
- Inline functions: `enter_lazy_tlb`, `init_new_context`, `destroy_context`, `activate_mm`, `deactivate_mm`.
- Data declarations: struct `task_struct`, struct `mm_struct`, struct `task_struct`, struct `mm_struct`, struct `mm_struct`, struct `mm_struct`.

## Control Flow
Callers enter through the inline helpers (`enter_lazy_tlb()`, `init_new_context()`, `destroy_context()`, `activate_mm()`, `deactivate_mm()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `activate_mm`, `deactivate_mm`, `destroy_context`, `enter_lazy_tlb`, `init_new_context`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- MM selftests, hugepage/userfaultfd tests, and boot-time page-table initialization exercise the relevant paths.
