# Research: sources/linux/drivers/net/ethernet/natsemi/jazzsonic.c

## Purpose

`jazzsonic.c` is the MIPS Jazz platform driver for onboard National Semiconductor SONIC Ethernet controllers. It performs platform resource probing, SONIC revision detection, MAC address extraction, descriptor allocation, netdev registration, IRQ open/close wrapping, and removal cleanup while reusing the shared SONIC core implementation.

## Important APIs/data structures

- `SONIC_READ()` and `SONIC_WRITE()` access memory-mapped SONIC registers through `dev->base_addr`.
- `known_revisions[]` contains accepted SONIC silicon revision IDs.
- `sonic_netdev_ops` wires open/stop to Jazz wrappers and Tx/stats/multicast/timeout helpers to shared SONIC code.
- `sonic_probe1()` validates the controller, resets it, reads the MAC address, sets 32-bit DMA mode, allocates descriptors, and configures netdev ops.
- `jazz_sonic_probe()` allocates the netdev, binds platform resources, calls `sonic_probe1()`, initializes messages, and registers the netdev.
- `jazz_sonic_device_remove()` unregisters and frees descriptors, memory region, and netdev.

## Control flow

- Platform probe reads the MMIO resource and IRQ, allocates `struct sonic_local` as netdev private data, assigns base address/IRQ, and calls `sonic_probe1()`.
- `sonic_probe1()` reserves the SONIC register memory, checks `SONIC_SR` against known revisions, issues software reset, reads three words from CAM address registers into the MAC address, configures 32-bit DMA mode, allocates shared descriptors, sets watchdog timeout, and clears tally counters.
- Netdev open requests the IRQ and calls shared `sonic_open()`; on failure it frees the IRQ.
- Netdev close calls shared `sonic_close()` and frees the IRQ.
- Remove unregisters the netdev and releases the DMA-coherent descriptor memory and MMIO reservation.

## Dependencies

- Depends on MIPS Jazz platform headers, Jazz DMA support, platform devices, DMA coherent allocation, and Linux netdevice APIs.
- Includes `"sonic.h"` for shared structures/register definitions and includes `"sonic.c"` directly for common SONIC implementation.
- Kconfig restricts it to `MACH_JAZZ`.

## Integration points

- Registers as platform driver `jazzsonic` with module alias `platform:jazzsonic`.
- Shared SONIC helpers provide actual packet send/receive, interrupt handling, stats, multicast, timeout, descriptor management, and open/close hardware logic.
- Platform firmware/board code must provide the MMIO resource and IRQ.

## Risks

- Direct inclusion of `sonic.c` means this translation unit depends on macro definitions such as `SONIC_READ()`/`SONIC_WRITE()` being set before inclusion.
- Revision detection accepts only listed IDs; unsupported but compatible hardware would fail probe.
- Register access casts `dev->base_addr` to volatile `unsigned int *`, so address width and spacing assumptions are platform-specific.
- Error cleanup must release both the memory region and DMA descriptors depending on where probe failed.

## Test/build signals

- Build requires a MIPS Jazz configuration with `CONFIG_MIPS_JAZZ_SONIC`.
- Probe success logs SONIC MMIO address, MAC, and IRQ, then `register_netdev()` succeeds.
- Runtime validation should test open/close IRQ handling, packet Tx/Rx through shared SONIC code, multicast configuration, Tx timeout recovery, and module/platform remove cleanup.
