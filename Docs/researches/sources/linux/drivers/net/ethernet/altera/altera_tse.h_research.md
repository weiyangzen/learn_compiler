# Research: sources/linux/drivers/net/ethernet/altera/altera_tse.h

## Purpose

This header is the shared contract for the Altera Triple-Speed Ethernet MAC driver. It defines the MAC register layout, command bits, DMA abstraction, per-buffer metadata, per-device private state, and CSR access helpers used by the Altera TSE implementation and ethtool support.

## Important APIs/Data Structures

- `struct altera_tse_mac` mirrors the device register block, including command configuration, FIFO thresholds, MAC address registers, statistics counters, hash table, MDIO windows, supplemental MAC addresses, and IEEE 1588 registers.
- `struct altera_tse_mdio` models the MDIO register window embedded in the MAC address space.
- `struct tse_buffer` stores an SKB, DMA address, length, list node, and whether the mapping was a page mapping.
- `struct altera_dmaops` abstracts SGDMA and MSGDMA backends with reset, IRQ control, TX submission, TX completion, RX descriptor, RX status, init/uninit, and RX start hooks.
- `struct altera_tse_private` is the netdev private state: MMIO bases, RX/TX rings, IRQs, FIFO depths, hash/unicast options, SGDMA descriptor memory, locks, PHY/phylink objects, ethtool message level, and DMA backend pointer.
- `csrrd32`, `csrrd16`, `csrrd8`, `csrwr32`, `csrwr16`, and `csrwr8` are inline offset-based MMIO access helpers.

## Control Flow

The header has no runtime control flow, but it shapes the driver's flow. Probe code fills `altera_tse_private`, picks an `altera_dmaops` instance, maps `altera_tse_mac`, and later netdev open/close/TX/RX paths use the register offsets and DMA hooks declared here. The `tse_csroffs()` macro ties C struct fields to hardware register offsets used throughout the implementation.

## Dependencies

The header depends on Linux networking, PHY, phylink, VLAN, list, and bit operation headers. It also depends on standard MMIO accessors through the inline CSR helpers. DMA backend implementations are not included here, but the callback table is the integration boundary for `altera_sgdma` and `altera_msgdma` code.

## Integration Points

`altera_tse_main.c` consumes almost every structure and macro in this header. `altera_tse_ethtool.c` uses the register layout and CSR helpers to report statistics and register dumps. `altera_utils.c` builds generic bit manipulation helpers on top of the CSR accessors.

## Risks

The register struct must exactly match hardware layout; field drift or padding assumptions would corrupt MMIO accesses. `tse_csroffs()` makes offset use convenient but also couples all register access to the C layout. `altera_tse_private` is shared across interrupt, NAPI, TX, probe, and phylink paths, so lock ownership around fields such as command configuration and rings must remain consistent.

## Test/Build Signals

Compile coverage should catch missing prototypes, incomplete types, and invalid callback signatures. Functional signals come from successful platform probe, netdev registration, MDIO/phylink setup, ethtool stats reads, and both SGDMA and MSGDMA open/TX/RX paths using the same `altera_dmaops` contract.
