# Research: sources/linux/drivers/net/ethernet/via/via-velocity.h

## Purpose
This header defines the private hardware and driver contract for `via-velocity.c`: descriptor formats, register offsets and bit masks, MII/PHY constants, WOL structures, option structures, private state, and low-level helper macros.

## Important APIs/Data Structures
Important structures include `struct rx_desc`, `struct tx_desc`, `struct velocity_rd_info`, `struct velocity_td_info`, `struct mac_regs`, `struct velocity_info_tbl`, `struct velocity_context`, `struct velocity_opt`, and `struct velocity_info`. Macros define register bit manipulation, descriptor ownership (`OWNED_BY_NIC`/`OWNED_BY_HOST`), RX/TX status bits, queue sizes, MIB counters, MAC registers, WOL flags, driver flags, MII status flags, and helper operations such as `mac_read_isr`, `mac_enable_int`, `mac_rx_queue_wake`, `mac_tx_queue_wake`, `MII_GET_PHY_ID`, and `AVAIL_TD`.

## Control Flow
The header itself has little direct control flow, but its inline helpers drive runtime behavior in the C file. `mac_eeprom_reload` polls EEPROM reload completion, `velocity_get_ip` reads the first IPv4 address under RCU, `velocity_update_hw_mibs` flushes and drains hardware MIB counters, and `init_flow_control_register` programs initial flow-control thresholds and receive buffer counts.

## Dependencies
The header assumes Linux networking, PCI/DMA, MMIO, MII, VLAN, RCU inet-device, and endian helper types are available through the including C file. Many macros rely on `readb`, `writeb`, `readw`, `writel`, and `velocity_mii_read`/`velocity_mii_write` being visible.

## Integration Points
It is included by `via-velocity.c` and is not a standalone public API. The C file uses it for all hardware register access, descriptor ring setup, MIB reporting, WOL packet programming, PHY-specific configuration, and driver-private netdev state. Its `struct mac_regs` layout mirrors the device MMIO map and must remain synchronized with hardware documentation.

## Risks
Several helpers are macro blocks rather than type-checked functions, so argument side effects and pointer type mistakes can be hard to diagnose. Descriptor layouts use packed little-endian fields and fixed buffer counts; changing them risks DMA ABI breakage. `velocity_get_ip` only records the first IPv4 address, limiting ARP WOL behavior. MMIO register struct fields are declared `volatile`, but ordering still depends on the C driver's explicit locks and barriers.

## Test/Build Signals
Compile validation comes through `via-velocity.c`. Good signals include no structure layout or macro type errors, successful checksum/VLAN offload builds, and successful PM/WOL builds with `CONFIG_INET`. Runtime validation should exercise descriptor ownership transitions, MIB counter reads, MII register access, WOL pattern programming, and interrupt enable/disable macros.
