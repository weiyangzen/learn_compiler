# Research: sources/linux/include/asm-generic/early_ioremap.h

## Purpose
Declares the early boot fixed-mapping ioremap API used before the normal vmalloc/ioremap machinery is available.

## Important APIs/Data Structures
- Inline functions: `early_ioremap_init`, `early_ioremap_setup`, `early_ioremap_reset`.
- Macros and aliases: `_ASM_EARLY_IOREMAP_H_`.
- Data declarations: 10 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`early_ioremap_init()`, `early_ioremap_setup()`, `early_ioremap_reset()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_GENERIC_EARLY_IOREMAP`, `CONFIG_MMU`.

## Dependencies
- Includes: `<linux/types.h>`.
- Configuration symbols: `CONFIG_GENERIC_EARLY_IOREMAP`, `CONFIG_MMU`.

## Integration Points
It integrates with driver I/O paths where address-space ordering, endian handling, and resource lifetime must match the architecture contract. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_GENERIC_EARLY_IOREMAP`, `CONFIG_MMU`.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.
