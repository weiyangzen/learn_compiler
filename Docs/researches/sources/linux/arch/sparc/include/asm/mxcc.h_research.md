# Research: sources/linux/arch/sparc/include/asm/mxcc.h

## Purpose
Defines Viking MXCC cache-controller register addresses, error/status bits, and a few inline access helpers.

## Important APIs/Data Structures
- Register offsets for streams, counts, control/status/reset/error/port registers.
- Control-register bit masks and error-register bit fields.
- Inline helpers `mxcc_set_stream_src`, `mxcc_set_stream_dst`, `mxcc_get_creg`, and `mxcc_set_creg`.

## Control Flow
Low-level cache-control code writes source/destination streams for block operations and reads or updates the control register through ASI-based loads/stores. `mxcc_get_creg()` clears the error register first, then reads the control register.

## Dependencies
- Requires ASI constants from surrounding low-level SPARC headers in consumers.

## Integration Points
CPU/cache initialization and hardware-specific cache maintenance for Viking/MXCC systems depend on these definitions.

## Risks
These are direct hardware register accesses with no abstraction barrier. Misprogramming MXCC control or stream registers can destabilize cache coherency.

## Test/Build Signals
Build signal is compilation of Viking/MXCC support code. Runtime signals are correct cache-controller setup and meaningful MXCC error handling.
