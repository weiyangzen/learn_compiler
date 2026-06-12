# Research: sources/linux/drivers/net/ethernet/natsemi/macsonic.c

## Purpose
`macsonic.c` is the Macintosh machine driver for National Semiconductor SONIC Ethernet controllers on onboard, comm-slot, Duo Dock, and NuBus Macintosh hardware. It supplies Macintosh-specific probing, register access, IRQ acquisition, DMA mode selection, PROM/CAM MAC address discovery, and bus-driver registration, then includes the shared SONIC core from `sonic.c`.

## Important APIs/Data Structures
The file defines `SONIC_READ()` and `SONIC_WRITE()` using NuBus word accesses plus `struct sonic_local.reg_offset`, allowing the shared core to use machine-specific register addressing. `enum macsonic_type` classifies supported board layouts and drives base address, PROM address, DCR flags, register offset, and 16/32-bit DMA selection. `macsonic_netdev_ops` wires Linux netdev operations to `macsonic_open()`, `macsonic_close()`, and shared core helpers such as `sonic_send_packet()`, `sonic_multicast_list()`, `sonic_tx_timeout()`, and `sonic_get_stats()`.

## Control Flow
Module initialization registers both a platform driver (`macsonic`) and a NuBus driver (`macsonic-nubus`). Platform probe allocates an Ethernet netdev, attaches `struct sonic_local`, probes onboard or comm-slot hardware, initializes common SONIC descriptors, prints device identity, and registers the netdev. NuBus probe skips PDS comm-slot systems, scans board function resources for network Ethernet resources, identifies a supported SONIC variant, configures hardware, and registers the netdev.

Open requests the primary IRQ and, for the A/UX remapped onboard interrupt case, also requests `IRQ_NUBUS_9`; then it calls `sonic_open()`. Close calls `sonic_close()` and releases the same IRQs. Removal unregisters the netdev, frees the coherent descriptor block allocated by the shared core, and frees the netdev.

## Dependencies
This file depends on Macintosh architecture services (`macintosh_config`, `hwreg_present()`, `via_alt_mapping`, Mac IRQ constants), NuBus resource traversal and register access, the Linux platform driver model, DMA coherent allocation through the shared SONIC core, and the definitions in `sonic.h`. The shared core is textually included after the platform-specific macros are defined, so this file's register access definitions are part of the compiled core.

## Integration Points
The main integration points are Linux netdev registration, platform and NuBus driver registration, NuBus resource identity matching, and shared SONIC core entry points. MAC address setup integrates with `eth_hw_addr_set()` and falls back to `eth_hw_addr_random()` when PROM and CAM data do not match known vendor prefixes. The driver exposes a platform alias `platform:macsonic`.

## Risks
The driver has board-specific heuristics for DMA width and register offset, especially comm-slot hardware; incorrect detection can corrupt descriptor or register access. MAC address detection has multiple fallbacks and assumes MacOS may already have initialized CAM entry 15. The platform open path has two-IRQ handling for onboard devices, so error unwinding must stay balanced. Coherent descriptor freeing depends on `lp->dma_bitmode` matching the mode used at allocation.

## Test/Build Signals
Build coverage requires the Macintosh SONIC configuration path and architecture headers that provide Mac/NuBus symbols. Runtime smoke signals include successful platform or NuBus probe, a printed SONIC revision/DMA width/register offset line, valid MAC assignment, `register_netdev()` success, open/close IRQ balancing, and traffic through the shared SONIC TX/RX path.
