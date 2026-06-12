# Research: sources/linux/arch/mips/include/asm/mach-tx49xx/mangle-port.h

## Purpose
This header defines how port I/O accesses are byte-swizzled on TX49xx. It tells generic inb/outb style helpers that addresses are not swizzled, while 16/32/64-bit values require endian conversion on the CPU side for certain access classes.

## Important APIs/data structures
- Address swizzle macros: `__swizzle_addr_b/w/l/q(port)` all return the original port.
- Data-swizzle macros: `ioswabb`, `ioswabw`, `ioswabl`, `ioswabq` and memory variants `__mem_ioswab*`.
- `ioswabw`, `ioswabl`, `ioswabq` invoke `le16_to_cpu`, `le32_to_cpu`, `le64_to_cpu`.

## Control flow
The macros are expanded inside generic port I/O helpers:
1. The helper chooses an address swizzle macro based on access width.
2. The TX49xx macro leaves the port address unchanged.
3. For register values, the helper applies the corresponding byte-order conversion macro before returning data to callers or before writing.

## Dependencies
- Relies on Linux endian-conversion macros and `__force`/`__le*` annotations being available from surrounding includes.

## Integration points
- Hooks into the generic asm-generic port I/O layer used by device drivers on TX49xx systems.
- Works alongside `ioremap.h` and `spaces.h` to define the full I/O access contract.

## Risks
- The asymmetry between `ioswab*` and `__mem_ioswab*` must match the exact semantics expected by generic helpers; misuse can double-swap or skip needed swaps.
- Since address swizzling is disabled, this file assumes TX49xx hardware exposes linear port ordering.

## Test/build signals
- Build signal is successful expansion in the generic port-I/O macros.
- Runtime signal is correct register values for little-endian device interfaces on TX49xx systems.
