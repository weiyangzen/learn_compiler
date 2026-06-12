# Research: sources/linux/drivers/net/fddi/defxx.h

## Purpose

`defxx.h` is the hardware and driver-private ABI header for `defxx.c`. It defines the PDQ port-interface command protocol, descriptor and consumer memory layouts, adapter register offsets, bus-interface register constants for EISA and PCI, endianness-sensitive producer/consumer views, packet header constants, driver return codes, and the `DFX_board_t` private state block used by the DEC DEFTA/DEFEA/DEFPA driver.

This header is not generic FDDI support. It is tightly scoped to the Digital PDQ/PFI/ESIC hardware model that `defxx.c` implements.

## Important APIs and Data Structures

- Basic hardware scalar aliases: `PI_UINT8`, `PI_UINT16`, and `PI_UINT32`.
- Address and counter formats: `PI_CNTR`, `PI_LAN_ADDR`, and `PI_STATION_ID`.
- DMA command payloads: `PI_CMD_START_REQ`, `PI_CMD_FILTERS_SET_REQ`, `PI_CMD_CHARS_SET_REQ`, `PI_CMD_SNMP_SET_REQ`, `PI_CMD_SMT_MIB_GET_RSP`, `PI_CMD_ADDR_FILTER_SET_REQ`, `PI_CMD_STATUS_CHARS_GET_RSP`, `PI_CMD_CNTRS_GET_RSP`, and many related response records.
- Command unions: `PI_DMA_CMD_REQ`, `PI_DMA_CMD_RSP`, and `PI_DMA_CMD_BUFFER`, each padded to the maximum command buffer size used by `defxx.c`.
- Host DMA memory layout: `PI_CONSUMER_BLOCK`, `PI_RCV_DESCR`, `PI_XMT_DESCR`, and `PI_DESCR_BLOCK`.
- Producer/consumer register unions: `PI_TYPE_1_PROD_REG`, `PI_TYPE_2_PROD_REG`, `PI_TYPE_1_CONSUMER`, and `PI_TYPE_2_CONSUMER`, with separate layouts for little-endian and big-endian hosts.
- Driver-private state: `DFX_board_t`, which stores coherent DMA allocations, descriptor and command pointers, producer-register shadows, CAM tables, filter flags, link state, receive and transmit buffer tracking, lock, bus address state, user-tunable adapter parameters, factory MAC, FDDI statistics, and private counters.

## Control Flow

The header itself has no executable control flow, but it dictates the control flow in `defxx.c` by encoding the finite adapter states, command identifiers, interrupt bits, descriptor flags, and register offsets used by the driver.

The command path flows through `PI_DMA_CMD_REQ` and `PI_DMA_CMD_RSP`: callers fill a union member based on `cmd_type`, post descriptors from `PI_DESCR_BLOCK`, and poll consumer indices in `PI_CONSUMER_BLOCK`. The port-control path uses `PI_PCTRL_M_*` commands and port data registers defined here. The receive/transmit path uses `PI_RCV_DESCR`, `PI_XMT_DESCR`, `PI_TYPE_2_PROD_REG`, and the FMC descriptor masks. Interrupt control uses `PI_HOST_INT_*`, `PI_TYPE_0_STAT_*`, and the port status state/halt masks.

Endianness control is compile-time. The producer and consumer register unions change field order under `__BIG_ENDIAN`, and `PI_PDATA_A_INIT_M_BSWAP_INIT` requests the byte-swapping mode needed by the adapter during initialization.

## Dependencies

- Kernel integer and network types are expected from the C file's includes, while this header directly includes no Linux headers itself. It relies on visible definitions such as `u8`, `u16`, `u32`, `dma_addr_t`, `spinlock_t`, `struct sk_buff`, `struct net_device`, `struct device`, `struct fddi_statistics`, and `FDDI_K_ALEN`.
- `defxx.c` must include kernel FDDI, networking, DMA, and bus headers before or alongside this file so `DFX_board_t` is valid.
- The constants are specific to the PDQ port specification, DEC ESIC EISA interface, and Digital PFI PCI interface.

## Integration Points

- `defxx.c` consumes nearly every section of this header: command definitions for firmware requests, descriptor block layouts for DMA rings, bus constants for EISA/PFI/TC resource setup, interrupt masks for open/close/IRQ flow, and `DFX_board_t` for netdev private data.
- Linux FDDI integration appears through `FDDI_K_ALEN`, FDDI frame length constants used by the C file, and `struct fddi_statistics` embedded in `DFX_board_t`.
- DMA integration depends on the alignment constants: descriptor block 8 KiB alignment, consumer block 64-byte alignment, and receive buffer 128-byte alignment for old boards.
- Bus integration is split between the TC PDQ CSR offset/length, EISA ESIC offsets and product IDs, and PCI PFI register definitions.

## Risks

- Structure layout is hardware ABI. Padding, field width, or endian changes can break DMA command buffers and descriptor rings.
- The header encodes many magic values and bit masks with no type safety. A caller can combine the wrong command, item code, or descriptor field without compile-time diagnostics.
- `DFX_board_t` mixes hardware state, OS state, statistics, DMA tracking, and bus resources. Changes to this structure can have broad effects across probe, open, IRQ, RX, TX, stats, and cleanup code.
- Some descriptor fields store DMA addresses as 32-bit values. That constrains valid DMA mappings and must be paired with suitable platform DMA capabilities.
- The big-endian and little-endian register union layouts must stay consistent with the hardware's byte-order behavior and with the initialization byte-swap bits.

## Test and Build Signals

- A primary build signal is that `defxx.c` compiles without structure-size, missing-type, or endian layout errors on little-endian and big-endian builds.
- Configuration-sensitive builds should exercise PCI, EISA, TC, and no-port-I/O cases because this header supplies constants for each path.
- Runtime validation signals include successful command request/response DMA, correct producer/consumer index advancement, accurate receive and transmit descriptors, valid MAC address reads, link state changes, and statistics values copied from SMT MIB and counter responses.
- Header-only changes should be treated as high risk because the best confirmation comes from real hardware or emulation capable of completing PDQ reset, INIT, START, RX, TX, and interrupt cycles.
