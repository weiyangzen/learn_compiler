# Research: sources/linux/drivers/net/ethernet/ibm/emac/mal.h

## Purpose

`mal.h` provides register constants, descriptor formats, feature flags, state structures, and exported helper prototypes for the IBM 4xx Memory Access Layer used by EMAC.

## Important APIs/Data Structures

- MAL DCR register constants cover config, error status, interrupt enable, channel active/reset, EOB, descriptor-error, channel table pointer, and receive buffer size registers.
- `mal_rx_size()`, `mal_tx_chunks()`, and `MAL_CHAN_MASK()` are core sizing and channel-mask helpers.
- `struct mal_descriptor` is the hardware TX/RX descriptor containing control, length, and data pointer.
- `struct mal_commac_ops` and `struct mal_commac` define the callback contract between MAL and each EMAC client.
- `struct mal_instance` tracks version, DCR host, channel counts, IRQs, NAPI state, channel masks, descriptor memory, and feature flags.
- `struct mal_regs` is the ethtool register snapshot shape.

## Control Flow

The header does not execute code directly. `mal.c` uses these definitions to allocate descriptor rings, program DCRs, drive NAPI, and expose register dumps. `core.c` uses the descriptor controls, channel helpers, and exported APIs when opening/closing EMAC devices and processing TX/RX.

## Dependencies

It relies on DCR types and Linux list/NAPI/netdev types through `core.h` inclusion paths. Feature availability is affected by IBM EMAC Kconfig symbols for interrupt coalescing and common error interrupts.

## Integration Points

This header is the contract between the generic MAL controller and EMAC ports. The descriptor format is shared by EMAC TX/RX code, the channel offsets are used to carve one coherent MAL allocation into per-port rings, and ethtool register dump layout is consumed by `core.c`.

## Risks

Descriptor bit definitions and ring offset calculations must match hardware exactly. `MAL_CHAN_MASK()` assumes a 32-bit high-bit-first channel map. The special RX channel divide-by-eight behavior lives in `mal.c`, so callers must still pass hardware channel IDs. Changing `NUM_TX_BUFF` or `NUM_RX_BUFF` changes the shared ring layout for every channel.

## Test/Build Signals

Compile coverage checks API consistency across `core.c` and `mal.c`. Runtime validation includes correct descriptor offsets, channel enable/disable behavior, receive buffer size programming, NAPI callbacks firing, and coherent ethtool register dumps with the expected TX/RX channel counts.
