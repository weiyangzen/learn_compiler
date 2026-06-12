# Research: sources/linux/drivers/net/ethernet/broadcom/tg3.h

## Purpose
`tg3.h` is the hardware and driver-private contract for the Broadcom Tigon3 Ethernet driver. It defines PCI IDs, register offsets, bit masks, DMA descriptor formats, ring sizes, statistics layouts, firmware metadata, feature flags, and the main `struct tg3` device state consumed by `tg3.c` and related support code.

## Important APIs/data structures
- Register definitions cover PCI config mirrors, mailbox registers, MAC control/status, DMA read/write controls, interrupt/status blocks, buffer manager controls, NVRAM, APE, and PHY/MII access.
- Descriptor/ring constants define standard, jumbo, and return-ring capacities and mailbox producer/consumer locations.
- `enum TG3_FLAGS` encodes hardware quirks and optional capabilities such as RSS/TSS, PTP, NVRAM absence, DMA bugs, APE/NCSI, reset work, and revision-family shortcuts.
- `struct tg3_firmware_hdr` describes firmware fragment metadata.
- `struct tg3` is the central per-device object: MMIO accessors, PCI/netdev pointers, NAPI vectors, ring sizing, locks, timers, cached register values, PHY/NVRAM state, PTP state, firmware handles, stats, and APE heartbeat data.
- Accessor macros such as `tg3_chip_rev_id`, `tg3_asic_rev`, and `tg3_chip_rev` normalize chip revision decoding.

## Control flow
This header has no executable flow beyond macros. Runtime flow is driven by code that reads these definitions: probe identifies PCI/chip/PHY IDs, setup populates `struct tg3`, RX/TX paths use ring and mailbox constants, reset/link/PHY paths use register masks, and ethtool/PTP/NVRAM paths use cached state in `struct tg3`.

## Dependencies
The file assumes Linux networking, PCI, firmware, ethtool, PTP, MDIO/MII, DMA, NAPI, timer, workqueue, and spinlock types from the including C files. It also depends on PCI vendor constants and endian-qualified integer types.

## Integration points
`tg3.c` is the primary consumer. The header is the ABI between the high-level netdev driver and the Tigon3 register map, so integration points include PCI probe tables, netdev open/stop, interrupt/NAPI service, PHY link management, ethtool statistics and settings, firmware loading, NVRAM access, PTP timestamping, and hardware reset/recovery.

## Risks
Register and bit-mask definitions are hardware-sensitive; a wrong value can break DMA, interrupt masking, PHY access, or reset. `struct tg3` layout is performance-sensitive because comments identify cacheline-oriented sections. Flag additions must remain before `TG3_FLAG_NUMBER_OF_FLAGS`, and ring-size changes must remain consistent with firmware/hardware limits. Many definitions encode revision-specific workarounds, so simplifying them risks regressions on older adapters.

## Test/build signals
Useful build signals are successful compilation of the `tg3` driver and absence of undefined register/flag symbols in `tg3.c`. Runtime signals include PCI probe across supported IDs, link negotiation, RX/TX traffic, interrupt/NAPI operation, ethtool stats, firmware/NVRAM reads, PTP timestamp behavior when enabled, suspend/resume, and reset recovery on affected chip revisions.
