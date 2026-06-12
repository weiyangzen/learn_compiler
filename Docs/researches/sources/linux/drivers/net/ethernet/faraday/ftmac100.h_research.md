# Research: sources/linux/drivers/net/ethernet/faraday/ftmac100.h

## Purpose
This header defines the FTMAC100 hardware contract used by `ftmac100.c`: register offsets, interrupt bits, MAC/PHY control bits, descriptor structures, and descriptor status/control fields.

## Important APIs/Data Structures
- `FTMAC100_OFFSET_*` macros define MMIO register locations for interrupt status/mask, MAC address, multicast hash, ring bases, DMA polling, MAC control/status, PHY control, and counters.
- `FTMAC100_INT_*` macros describe interrupt status and mask bits consumed by the driver.
- `FTMAC100_MACCR_*` macros control transmit/receive DMA, reset, multicast/promiscuous modes, CRC handling, full duplex, and long/runt/broadcast receive behavior.
- `struct ftmac100_txdes` and `struct ftmac100_rxdes` are 16-byte aligned hardware descriptors containing three hardware-visible words plus a software-only word.
- `FTMAC100_TXDES*` and `FTMAC100_RXDES*` macros encode ownership, length, segment, interrupt, end-of-ring, and error bits.

## Control Flow
The header has no runtime control flow. Its definitions are consumed by the C driver when programming registers, constructing descriptor rings, checking DMA ownership, decoding hardware errors, and configuring receive filtering.

## Dependencies
The descriptor fields use kernel endian types such as `__le32`. The header is tightly coupled to the FTMAC100 register map and descriptor layout expected by the hardware and by `ftmac100.c`.

## Integration Points
The C driver includes this header directly. Any platform binding, register programming, or descriptor manipulation for FTMAC100 must remain consistent with these constants. The software-only descriptor words are used by the driver to attach `struct page *` and `struct sk_buff *` backpointers.

## Risks
- The descriptor software pointer slots are declared `unsigned int`, which truncates pointers on 64-bit-capable builds if this driver is ever used there.
- Buffer-size fields are limited to 11 bits; `ftmac100.c` enforces this with compile-time checks for RX and maximum packet sizes.
- Incorrect bit definitions would produce compile-clean but hardware-broken behavior because most usage is direct MMIO or DMA descriptor programming.

## Test/Build Signals
Compile signals include successful inclusion by `ftmac100.c` and descriptor size/alignment compatibility. Runtime validation is indirect: successful reset, ring base programming, RX/TX completion, multicast filtering, and MDIO operations all depend on these definitions being accurate.
