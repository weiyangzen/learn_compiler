# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_hw.h

## Purpose
- This header defines the TSNEP and EtherCAT MAC hardware interface used by the Engleder TSN endpoint driver.
- It provides register offsets, bit masks, shifts, queue address calculation, descriptor sizes, gate-control-list layout, and TX/RX descriptor structures.

## Important APIs/Data Structures
- Common MAC registers include type/revision/version, system time, clock rate, interrupt enable/active/acknowledge, reset, counters, interrupt delay, link status, MDIO control/status, and MAC statistics.
- TSNEP-specific constants include `TSNEP_MAC_SIZE`, `TSNEP_QUEUE_SIZE`, `TSNEP_QUEUE(n)`, `TSNEP_MAX_QUEUES`, `TSNEP_MAX_FRAME_SIZE`, descriptor sizing, queue control, descriptor address registers, MAC address registers, RX filters, gate control, GCL windows, and RX assignment registers.
- Gate-control data uses `struct tsnep_gcl_operation` and constants such as `TSNEP_GCL_COUNT`, `TSNEP_GCL_INSERT`, `TSNEP_GCL_CHANGE`, `TSNEP_GCL_LAST`, and `TSNEP_GCL_MIN_INTERVAL`.
- Descriptor structures are `struct tsnep_tx_desc`, `struct tsnep_tx_desc_wb`, `struct tsnep_rx_desc`, `struct tsnep_rx_desc_wb`, and `struct tsnep_rx_inline`.
- Descriptor flags describe owner counters, length, interrupt and extended writeback flags, TX last-fragment/data-after-desc flags, TX error flags, DMA delay fields, RX buffer sizing, and inline timestamp/counter metadata.

## Control Flow
- Driver code computes per-queue register offsets with `TSNEP_QUEUE(n)`: queue 0 registers are in the MAC register block, and additional queues are spaced by `TSNEP_QUEUE_SIZE` after `TSNEP_MAC_SIZE`.
- Initialization code uses reset, descriptor address, control, interrupt, MAC address, RX filter, and MDIO constants to bring hardware up.
- TX/RX datapath code fills descriptor structures, sets owner/length/flag fields, and reads writeback structures for completion, timing, and error state.
- PTP and timestamp paths read system time/counter registers and inline RX/TX timestamp fields.
- Traffic control and gate-control code programs GCL operations into GCL A/B regions and switches active lists through gate-control registers.
- Ettool reads statistics and register blocks using these offsets and masks.

## Dependencies
- Includes Linux integer types for fixed-width and little-endian descriptor fields.
- Relies on `SZ_2K` and `sizeof_field` style kernel definitions being available through the broader include context.
- Consumed by `tsnep.h` and, through it, the TSNEP main, ethtool, PTP, TC, RXNFC, XDP, and self-test implementations.

## Integration Points
- Provides the hardware contract for every TSNEP source file that touches MMIO or descriptors.
- `tsnep_ethtool.c` uses `TSNEP_MAC_SIZE`, `TSNEP_QUEUE_SIZE`, `TSNEP_QUEUE()`, `ECM_STAT`, and RX statistic masks.
- `tsnep.h` uses descriptor sizing, queue count, GCL operation layout, and descriptor structure definitions to build software ring state.

## Risks
- Register and bit definitions are hardware ABI. Any offset, mask, or shift error can cause silent device misconfiguration or incorrect stats.
- `TSNEP_DESC_SIZE` and `TSNEP_DESC_OFFSET` are defined twice with the same values; keeping them equal is required to avoid confusing future edits.
- `TSNEP_QUEUE(n)` uses a GNU statement expression and `typeof`, so it is kernel/GCC-style C rather than freestanding C.
- `TSNEP_MAX_FRAME_SIZE` documents that hardware can support 16 KiB but the driver constant is 2 KiB; MTU and buffer sizing changes need a broader audit.
- Descriptor structures use little-endian fields and fixed layout; any padding or endian misuse affects DMA-visible memory.

## Test/Build Signals
- Build signals include successful compilation of all TSNEP objects that include this header and no macro redefinition warnings beyond intentional identical definitions.
- Hardware bring-up signals include correct version/queue count discovery, interrupt enable/ack behavior, MDIO transactions, descriptor DMA operation, MAC address/filter programming, and link status reporting.
- Feature signals include valid ethtool register/stat dumps, PTP timestamp reads, gate-control list programming, RX assignment behavior, and TX/RX descriptor completion parsing.
