# Research: sources/linux/arch/powerpc/platforms/ps3/gelic_udbg.c

## Purpose
This file implements an early debug console backend that sends `udbg` output as GELIC UDP broadcast packets directly through the PS3 hypervisor network interface.

## Important APIs/Data Structures
- `struct gelic_descr` models the GELIC DMA descriptor format.
- `struct debug_block` packages one descriptor plus the transmit packet buffer.
- `udbg_init_ps3gelic()` installs `ps3gelic_udbg_putc()` into `udbg_putc`.
- `udbg_shutdown_ps3gelic()` removes the hook and tears down DMA/device state.
- `map_dma_mem()` and `unmap_dma_mem()` create and tear down the device DMA mapping using LV1 calls.

## Control Flow
Initialization starts in `gelic_debug_init()`. It opens the GELIC device through LV1, maps the statically allocated debug block into device DMA space, zeroes the block, fills the descriptor buffer address, and queries LV1 for the MAC address and VLAN configuration. It then synthesizes Ethernet, optional VLAN, IPv4, and UDP headers targeting broadcast on port `18194`, and sets the payload pointer range.

The active console path is `ps3gelic_udbg_putc()`, which appends each byte to the packet payload buffer. A newline or a full payload triggers `gelic_sendbuf()`, which computes lengths and the IP header checksum, marks the descriptor as card-owned, starts TX DMA through LV1, and busy-waits until the descriptor status changes.

Shutdown unmaps the DMA region, closes the device, and clears `udbg_putc`.

## Dependencies
- PS3 LV1 network-control and DMA hypercalls.
- The `udbg` early-debug infrastructure.
- Networking header definitions for Ethernet, VLAN, IP, and UDP layout.

## Integration Points
- Built only when early GELIC debug is requested by configuration.
- Provides a transport for early kernel diagnostics before full network drivers are available.
- Exports `udbg_shutdown_ps3gelic()` for external teardown users.

## Risks
- LV1 failures call `lv1_panic(0)`, so this path is intentionally unforgiving.
- Transmission is busy-waited and broadcast-only, making it suitable for early debug but not general logging.
- The code hand-builds headers and checksum logic, so format mistakes would silently produce unreadable packets.

## Test/Build Signals
- Controlled by `CONFIG_PPC_EARLY_DEBUG_PS3GELIC` in the Makefile.
- Runtime evidence is UDP broadcast traffic on port `18194`.
- The static aligned debug block and direct `udbg_putc` hook make this clearly an early-console path rather than a normal driver.
