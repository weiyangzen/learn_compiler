# Research: sources/linux/drivers/net/ethernet/atheros/alx/alx.h

## Purpose
This header defines the ALX driver's internal software state for PCIe Ethernet operation, including buffer tracking, RX/TX queues, NAPI vector state, private driver state, and the exported ethtool ops declaration.

## Important APIs/Data Structures
- `struct alx_buffer` tracks an skb plus DMA address/length metadata.
- `struct alx_rx_queue` owns RRD/RFD descriptor rings, DMA addresses, buffers, and RX indices.
- `struct alx_tx_queue` owns TPD descriptor rings, buffers, queue indices, and producer/consumer register IDs.
- `struct alx_napi` ties NAPI instances to optional TX/RX queues and interrupt vector metadata.
- `struct alx_priv` is the netdev private object containing `struct alx_hw`, ring memory, NAPI arrays, locks, work items, ring sizes, and configuration.

## Control Flow
The header has no executable control flow. It defines the objects allocated, initialized, and freed by `main.c`, and the hardware state embedded from `hw.h`.

## Dependencies
It includes Linux type, etherdevice, DMA mapping, and spinlock APIs plus local `hw.h` for descriptors and `struct alx_hw`.

## Integration Points
`main.c` allocates and operates all structures defined here. `ethtool.c` accesses `struct alx_priv` and `struct alx_hw` for message levels, pause settings, link settings, and stats. `hw.c` operates on the embedded hardware object but does not own the netdev/ring lifecycle.

## Risks
Queue and NAPI arrays have fixed maxima (`ALX_MAX_NAPIS`, hardware max queues), so allocation logic must keep `num_*` fields within these bounds. DMA metadata in `struct alx_buffer` must be set and cleared consistently to avoid double unmaps or leaks.

## Test/Build Signals
Compile-time validation comes from all ALX objects sharing this header. Runtime validation is visible through correct queue allocation, interrupt vector mapping, ring cleanup, and ethtool access to driver state.
