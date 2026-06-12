# Research: sources/linux/include/asm-generic/flat.h

## Purpose
Provides generic flat binary loader architecture hooks.

## Important APIs/Data Structures
- Inline functions: `flat_get_addr_from_rp`, `flat_put_addr_at_rp`.

## Control Flow
Callers enter through the inline helpers (`flat_get_addr_from_rp()`, `flat_put_addr_at_rp()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`. Architecture-provided symbols can short-circuit defaults through guards such as `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`. Error paths are encoded as negative errno-style values where the fallback cannot complete the requested architecture operation. User-memory paths are fault-aware and return kernel errno values instead of assuming the access succeeds.

## Dependencies
- Includes: `<linux/uaccess.h>`.
- Configuration symbols: `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`.
