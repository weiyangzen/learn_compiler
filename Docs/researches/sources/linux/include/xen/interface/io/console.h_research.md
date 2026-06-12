# Research: sources/linux/include/xen/interface/io/console.h

## Purpose
This header defines the shared-page ABI for Xen guest console I/O. It provides fixed input and output character rings plus producer/consumer indexes and a backend connection flag.

## Important APIs/Data Structures
`XENCONS_RING_IDX` is the ring index type. `MASK_XENCONS_IDX(idx, ring)` wraps an index to a specific ring array. `struct xencons_interface` contains `in[1024]`, `out[2048]`, `in_cons`, `in_prod`, `out_cons`, `out_prod`, and `connection`. Connection states are `XENCONSOLE_DISCONNECTED` and `XENCONSOLE_CONNECTED`.

## Control Flow
The backend writes guest input into `in` and advances `in_prod`; the frontend consumes and advances `in_cons`. The frontend writes output into `out` and advances `out_prod`; the backend drains and advances `out_cons`. The connection flag tells the frontend whether the backend is servicing the console.

## Dependencies
The header only requires fixed-width integer types from the including context. The shared page is usually advertised through Xen-specific console setup outside this file.

## Integration Points
It integrates with reserved grant-table entries for console setup, HVM console parameters, event-channel notification, and guest early/boot console drivers.

## Risks
The input and output rings have different sizes, so code must use the correct array when masking. Producers must avoid overwriting unread data. Treating a disconnected backend as connected can lead to unbounded buffered output or lost diagnostics.

## Test/Build Signals
Build signals are struct availability and index macro compilation. Runtime signals include bidirectional console traffic, wrap-around correctness, and correct behavior when `connection` changes between disconnected and connected.
