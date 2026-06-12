# Research: sources/linux/drivers/net/ethernet/amd/mvme147.c

## Purpose

This file implements the Motorola MVME147 onboard LANCE Ethernet driver. It is a thin board-specific wrapper around the generic `7990.h` LANCE implementation, providing MVME147 probing, MAC-address construction from firmware memory, DMA buffer allocation, LANCE register access callbacks, PCC interrupt enable/disable, and module registration.

## Important APIs/Data Structures

- `struct m147lance_private` embeds the generic `struct lance_private` and tracks the allocated DMA buffer RAM address.
- `lance_netdev_ops` maps local open/close wrappers and generic LANCE TX, multicast, timeout, MAC validation, and MAC address operations into the netdev layer.
- `m147lance_writerap()`, `m147lance_writerdp()`, and `m147lance_readrdp()` provide big-endian LANCE register access at `MVME147_LANCE_BASE`.
- Function-pointer typedefs adapt local callback signatures to the generic `7990.h` callback fields.
- Ring sizes are configured with two TX and eight RX buffers for the generic LANCE code.

## Control Flow

- Module initialization calls `mvme147lance_probe()` once and stores the returned netdev globally.
- `mvme147lance_probe()` checks the machine type and single-call guard, allocates an Ethernet device, fills base address/netdev ops/DMA, builds the MAC address from `ETHERNET_ADDRESS` with the Motorola OUI prefix, allocates 32 KB of DMA-capable pages for the generic init block and packet buffers, initializes generic LANCE private fields and callbacks, registers the netdev, and logs base, IRQ, and MAC.
- `m147lance_open()` calls generic `lance_open()`, clears pending PCC LAN interrupts, and enables IRQ 4 in `m147_pcc->lan_cntrl`.
- `m147lance_close()` disables PCC LAN interrupts and calls generic `lance_close()`.
- Module exit unregisters the netdev, frees the 32 KB DMA pages, and frees the netdev.

## Dependencies

- Linux netdevice, etherdevice, skbuff, interrupt, page allocation, IO, and module APIs.
- MVME147 platform headers for machine detection, LANCE base/IRQ, PCC control, and firmware Ethernet address.
- `7990.h` for generic Am7990 LANCE implementation details and callbacks.

## Integration Points

- This is a singleton machine driver rather than a bus-enumerated device.
- Generic LANCE code handles most data-path and multicast behavior through the embedded `struct lance_private`.
- Board interrupt control is through MVME147 PCC `lan_cntrl`, separate from generic LANCE CSR interrupt enable.
- The allocated DMA pages are used as both CPU and LANCE-visible init-block/buffer memory.

## Risks

- The driver assumes physical/CPU addresses of `__get_dma_pages()` memory are suitable for the LANCE address view by storing the same pointer in `init_block` and `lance_init_block`.
- Open/close ordering depends on generic LANCE interrupt registration plus board-level PCC enablement.
- The MAC address extraction assumes firmware memory format and fixed OUI prefix.
- Probe failure after `called++` prevents later retries even if allocation or registration fails.

## Test/Build Signals

- Build signal: MVME147/m68k configuration must provide platform symbols and generic 7990 definitions.
- Probe signal: successful registration logs "MVME147 at" with base address, IRQ, and hardware address.
- Runtime signal: generic LANCE packet flow plus PCC interrupt delivery validate the wrapper.
- Cleanup signal: module exit should unregister, free the allocated pages with order 3, and free the netdev.
