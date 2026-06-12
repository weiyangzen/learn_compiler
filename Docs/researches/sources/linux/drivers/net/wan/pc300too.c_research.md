# Research: sources/linux/drivers/net/wan/pc300too.c

## Purpose
`pc300too.c` is the Cyclades PC300 PCI synchronous serial driver. It provides board-specific PCI/PLX/SCA-II setup, card type detection, memory ring layout, sync-serial interface control, and HDLC netdevice registration for PC300 RSV/X21 cards.

## Important APIs/data structures
`plx9050` maps PLX PCI9050 registers. `port_t` stores NAPI, netdevice, card pointer, lock, sync settings, RX/TX ring positions, interface type, SCA register values, and channel number. `card_t` stores card type, port count, mapped RAM/SCA/PLX bases, saved PLX init-control value, ring counts, buffer offset, IRQ, and port array. The file includes `hd64572.c` for SCA-II operations.

## Control flow
PCI probe enables the device, requests regions, maps PLX/SCA/RAM resources, works around a PLX read bug, detects card type and port count, allocates per-port HDLC devices, resets/reloads the PLX, detects RAM, selects PCI or crystal clock, computes ring layout, enables bridge interrupts, requests IRQ, initializes SCA, sets per-port HDLC attach/xmit hooks, initializes ports, and registers devices. Open calls `hdlc_open()`, opens SCA, and applies interface settings. Ioctl reports or updates interface/clock/loopback settings, selecting X.21, V.35, or V.24 depending on card type and request.

## Dependencies
The driver depends on PCI APIs, I/O memory mapping, PLX registers, HD64572 helper code, generic HDLC, sync-serial ioctl structures, module parameters, and shared IRQ handling.

## Integration points
The PCI ID table binds Cyclades PC300 devices. Registered HDLC netdevices use `hdlc_start_xmit`, `sca_attach`, and `sca_xmit`. Generic HDLC protocols are selected through delegated `hdlc_ioctl()` calls.

## Risks
The source notes TE card types are not fully supported. PLX reset/reload ordering and the local configuration read workaround are hardware-sensitive. Interface switching manipulates PLX `init_ctrl` bits for RSV media and must preserve saved values. Ring sizing depends on detected RAM and can fail if too small.

## Test/build signals
Signals include PCI probe logs with card type/RAM/IRQ/ring counts, successful registration of one or two ports, ioctl changes for V.35/V.24/X.21 clocks, SCA TX/RX operation, and clean PCI remove cleanup.
