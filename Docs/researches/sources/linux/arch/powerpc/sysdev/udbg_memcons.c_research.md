# Research: sources/linux/arch/powerpc/sysdev/udbg_memcons.c

## Purpose
Implements an in-memory `udbg` backend that writes debug console output into a circular buffer and reads input from a shared memory buffer.

## Important APIs/Data Structures
The external API is `udbg_init_memcons()`. The private `struct memcons` tracks output and input buffer boundaries and current positions. The runtime callbacks installed into the debug layer are `memcons_putc()`, `memcons_getc()`, and `memcons_getc_poll()`.

## Control Flow
`udbg_init_memcons()` publishes the three memory-console callbacks into the global `udbg_*` function pointers. Output writes a byte at the current position, issues a write barrier, and advances the circular pointer. Polled input checks whether the current slot is non-zero, consumes the byte, clears it, wraps or rewinds the pointer as needed, and returns `-1` when no input is available. Blocking input loops on the polled version with `cpu_relax()`.

## Dependencies
Depends on the low-level PowerPC debug console API in `asm/udbg.h`, memory barriers, page/processor helpers, and configuration sizes `CONFIG_PPC_MEMCONS_OUTPUT_SIZE` and `CONFIG_PPC_MEMCONS_INPUT_SIZE`.

## Integration Points
This backend is useful for very early or hypervisor/debug scenarios where debug I/O must be visible through a memory region rather than a serial device.

## Risks
There is no locking; the design assumes simple producer/consumer semantics and uses barriers only for visibility. Misuse by multiple writers or unexpected readers could corrupt the circular buffer state. Input emptiness is encoded through NUL bytes, so binary input is not supported.

## Test/Build Signals
There are no explicit tests. Runtime confidence comes from observing debug output accumulate in `memcons_output` and from successful consumption of injected characters in `memcons_input`.
