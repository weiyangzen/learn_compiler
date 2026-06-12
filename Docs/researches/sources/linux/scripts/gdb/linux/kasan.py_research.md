# Research: sources/linux/scripts/gdb/linux/kasan.py

## Purpose
`kasan.py` registers a command that translates a kernel memory address to its KASAN shadow address for generic or software-tag KASAN configurations.

## Important APIs/data structures
- `KasanMemToShadow` registers `lx-kasan_mem_to_shadow` when KASAN constants indicate support.
- `p_ops` caches `mm.page_ops().ops`.
- `kasan_mem_to_shadow(addr)` applies `(addr >> KASAN_SHADOW_SCALE_SHIFT) + KASAN_SHADOW_OFFSET`.

## Control flow
The command parses one hex address argument, lazily initializes page/KASAN ops, computes the shadow address, and prints it. Invalid argument count triggers helper text and a GDB error.

## Dependencies
It depends on GDB Python, `linux.constants`, and `linux.mm`.

## Integration points
It gives debugger users the same address translation used by KASAN internals, useful when inspecting shadow memory manually.

## Risks
The support check in `invoke()` uses boolean precedence that should be reviewed carefully against intended generic-or-sw-tags behavior. The command is only registered for relevant configs, and constants must match the target kernel.

## Test/build signals
Signals include command registration on KASAN-enabled kernels and computed shadow addresses matching kernel macros for known sample addresses.
