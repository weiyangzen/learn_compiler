# Research: sources/linux/drivers/net/ethernet/cortina/gemini.h

## Purpose
This header defines the Cortina Gemini GMAC/TOE register map, queue IDs, interrupt bits, descriptor formats, register unions/bitfields, queue pointer helpers, and constants used by `gemini.c`.

## Important APIs/Data Structures
- Queue IDs and queue-header base macros describe non-TOE, TOE, default, class, and interrupt queues.
- Register offset macros cover global TOE, GMAC DMA, GMAC MAC, interrupt, hash, and queue-threshold blocks.
- Descriptor types include TX/RX descriptor unions/structs and `struct nontoe_qhdr`.
- Bitfield unions describe DMA pointers, queue thresholds, GMAC config/status, AHB/queue weights, RX status/checksum, and flow-control settings.
- Pointer helpers such as `GET_RPTR`, `GET_WPTR`, `SET_RPTR`, `SET_WPTR`, and `RWPTR_DISTANCE` support ring math.

## Control Flow
The header itself executes no logic except macros. `gemini.c` uses these definitions to program hardware registers, interpret descriptors, compute ring wrap distances, and decode RX/TX status.

## Dependencies
Includes `<linux/bitops.h>` and relies on Linux integer/MMIO accessors in consuming files. Layout must match Gemini hardware documentation.

## Integration Points
Every hardware access in `gemini.c` depends on this header. Kconfig/Makefile build `gemini.c`, which includes this header directly.

## Risks
This is a hardware ABI map; incorrect bitfields or offsets can cause DMA corruption, interrupt loss, or broken link setup. Many macros encode queue sizes/orders, so off-by-one ring math changes are high risk.

## Test/Build Signals
Compile-time use catches missing definitions. Runtime validation comes from successful DMA queue setup, link negotiation, RX/TX traffic, interrupt handling, and ethtool statistics matching hardware counters.
