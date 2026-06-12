# Research: sources/linux/tools/include/linux/kernel.h

## Purpose
Collects common kernel-style utility macros, endian conversion aliases, BUG helpers, formatting declarations, and compatibility stubs for tools.

## Important APIs/data structures
`_RET_IP_`, `PERF_ALIGN`, `offsetof`, `max`, `min`, `max_t`, `min_t`, `clamp`, `BUG_ON`, `BUG`, endian conversion macros, `vscnprintf`, `scnprintf`, `scnprintf_pad`, `ARRAY_SIZE`, `current_gfp_context`, and `synchronize_rcu`.

## Control flow
Type-safe min/max evaluate arguments once and enforce matching types. BUG maps to `assert` unless `NDEBUG` disables the check. Endian macros either swap or no-op based on host byte order.

## Dependencies
Includes standard varargs/stddef/assert, `linux/build_bug.h`, `linux/compiler.h`, `linux/math.h`, `linux/panic.h`, endian/byteswap headers, and `linux/container_of.h`.

## Integration points
A foundational include for many tools headers needing common kernel macros.

## Risks
Endian conversion macros are function-like names that may expand to empty replacements for no-op cases. BUG behavior differs between debug and `NDEBUG` builds.

## Test/build signals
Compile broad consumers; unit checks for min/max type enforcement, alignment, endian round trips, and `ARRAY_SIZE`.
