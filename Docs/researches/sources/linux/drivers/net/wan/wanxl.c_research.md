# Research: sources/linux/drivers/net/wan/wanxl.c

## Purpose
`wanxl.c` is the host-side PCI driver for SBE wanXL serial cards. It loads card firmware into onboard memory, sets up shared DMA status/descriptor structures, handles PLX doorbell interrupts, exposes one to four HDLC netdevices, and implements open/close/TX/RX/cable handling.

## Important APIs/data structures
`struct port` stores a netdevice, parent card, TX lock, port number, clock type, TX ring indices, and outstanding TX skbs. `struct card_status` is the coherent shared memory layout containing RX descriptors and four per-port status blocks. `struct card` stores PCI/PLX resources, IRQ, RX ring state, coherent status memory, and flexible-array ports. Shared descriptor and status definitions come from `wanxl.h`, and firmware bytes come from `wanxlfw.inc`.

## Control flow
PCI probe enables the device, sets a temporary 28-bit DMA mask for coherent memory, allocates shared status, restores a 32-bit streaming DMA mask, maps PLX registers, waits for PUTS diagnostics, reads onboard RAM size, commands byte-swap mode, allocates RX skbs, maps onboard memory, copies firmware to `PDM_OFFSET`, writes shared status addresses for firmware, aborts/jumps into firmware, waits for firmware init, requests IRQ, allocates/registers HDLC netdevices, and reports cable state. Interrupt handling reads PLX doorbells and dispatches TX completion, cable changes, and RX completion. TX maps skb data into a TX descriptor and rings the card. RX consumes shared RX descriptors, unmaps DMA, sets HDLC protocol, and queues packets upward. Open/close exchange doorbells with firmware and wait for firmware status.

## Dependencies
The driver depends on PCI, DMA mapping/coherent allocation, PLX9060 mailbox/doorbell registers, generic HDLC, netdevice APIs, firmware include output, and shared constants from `wanxl.h`.

## Integration points
Generic HDLC calls `wanxl_attach()` for encoding/parity validation and `wanxl_xmit()` for frame transmission. Firmware and host share `card_status`, `port_status_t`, `desc_t`, packet status values, and doorbell bits defined in `wanxl.h`. PCI IDs bind WANXL100/200/400 variants and determine port count.

## Risks
The card's QUICC access limitation drives unusual DMA mask changes; coherent allocation placement is critical. Firmware loading and PLX mailbox handshakes can timeout. TX/RX descriptor ownership is split between host and card, so stale status or missing DMA unmap can leak buffers. Cable state controls carrier and depends on firmware-provided status bits.

## Test/build signals
Signals include PUTS completion, byte-swap command success, firmware init mailbox value, PCI log with RAM and IRQ, registered port names, cable/personality logs, TX completion doorbells, RX doorbells, and clean unload with firmware reset and DMA cleanup.
