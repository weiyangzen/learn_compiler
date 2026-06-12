# Research: sources/linux/drivers/net/ethernet/atheros/atlx/atl2.h

## Purpose

`atl2.h` is the private header for the Atheros/Attansic L2 Fast Ethernet driver. It declares the driver's MMIO access macros, hardware helper prototypes, L2-specific register offsets and bits, descriptor/status formats, PHY/media constants, and the main software state structures used by `atl2.c`.

## Important APIs/data structures

The MMIO macros `ATL2_READ_REG()`, `ATL2_WRITE_REG()`, byte/word variants, array variants, and `ATL2_WRITE_FLUSH()` centralize register access against `struct atl2_hw::hw_addr`.

`struct tx_pkt_header`, `struct tx_pkt_status`, and `struct rx_pkt_status` describe the hardware-visible packet metadata. The file also provides mask/shift constants intended to replace the bitfields, but the driver currently still uses the bitfields directly. `struct rx_desc` combines RX status with a fixed 1536-byte packet storage area minus status size.

`struct atl2_hw` stores MMIO state, MAC timing parameters, flow-control thresholds, link/media advertisement state, PCI identity fields, flash vendor, MAC addresses, and PHY configuration state. `struct atl2_adapter` wraps the netdev, PCI device, timers, work items, IRQ/MSI flags, coherent ring memory, TX/RX ring pointers, interrupt timing, Wake-on-LAN state, and the embedded `atl2_hw`.

## Control flow

This header is consumed by `atl2.c` from initialization through teardown. Probe populates `atl2_hw` and `atl2_adapter`; open allocates and partitions rings according to sizes stored in the adapter; TX and RX paths interpret descriptors and status bitfields; interrupt and link code uses the ISR masks and PHY constants; ethtool and suspend/resume paths use the EEPROM, WOL, and PCI register definitions.

The header's static function prototypes support the implementation pattern in `atl2.c`, where hardware helper functions are defined later in the same translation unit but referenced earlier by netdev and ethtool functions.

## Dependencies

The header includes Linux atomic, netdevice, PCI, delay, interrupt, and Ethernet definitions plus the shared `atlx.h` register/constants header. It assumes a PCI/MMIO networking environment and exposes DMA address types through ring header and adapter fields.

## Integration points

`atl2.c` is the only listed source that uses this header directly. The included `atlx.h` supplies common register definitions for Attansic-family hardware, while this header narrows those definitions to L2-specific descriptor layout, interrupt mask composition, SRAM/descriptor register offsets, and private state.

## Risks

The descriptor structs use C bitfields for hardware data layout. The nearby mask/shift definitions show the intended safer representation, but they are not used by the current implementation. Several declarations are `static` prototypes in a header, which is only reasonable because the header is used by the implementation translation unit rather than as a broad public API. The RX descriptor embeds fixed-size packet storage, so MTU limits and ring sizing must remain consistent with `atl2.c` and the hardware's 1536-byte RX block assumption.

## Test/build signals

Build validation is mainly through compiling `atl2.c` with this header. Warnings around bitfields, packed layout, pointer arithmetic, or unused static prototypes would be meaningful. Runtime validation is indirect: correct ring allocation, link setup, multicast/VLAN filtering, ethtool register dumps, and RX/TX status accounting all depend on these definitions matching hardware.
