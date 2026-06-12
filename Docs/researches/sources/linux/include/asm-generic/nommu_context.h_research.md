# Research: sources/linux/include/asm-generic/nommu_context.h

## Purpose
Defines generic no-MMU context-switch hooks for architectures without address-space switching hardware.

## Important APIs/Data Structures
- Inline functions: `switch_mm`.
- Data declarations: struct `mm_struct`, struct `task_struct`.

## Control Flow
Callers enter through the inline helpers (`switch_mm()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: `<asm-generic/mm_hooks.h>`, `<asm-generic/mmu_context.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- MM selftests, hugepage/userfaultfd tests, and boot-time page-table initialization exercise the relevant paths.
