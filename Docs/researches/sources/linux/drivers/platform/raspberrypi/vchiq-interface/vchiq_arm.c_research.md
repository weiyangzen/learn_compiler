# Research: sources/linux/drivers/platform/raspberrypi/vchiq-interface/vchiq_arm.c

## Purpose
This file is the ARM/Linux platform layer for Raspberry Pi VCHIQ. It allocates shared DMA slot memory, initializes the firmware channel, handles the doorbell interrupt, exposes kernel-facing service APIs, tracks VideoCore use counts, registers VCHIQ child devices, and wires module initialization.

## Important APIs/Data Structures
- `struct vchiq_arm_state` tracks keepalive thread state, suspend/resume locks, peer and VideoCore use counts, and first-connect state.
- `struct vchiq_platform_info` instances describe cache-line size differences for BCM2835 and BCM2836.
- Public APIs include `vchiq_initialise()`, `vchiq_shutdown()`, `vchiq_connect()`, `vchiq_open_service()`, `vchiq_bulk_transmit()`, `vchiq_bulk_receive()`, `vchiq_use_service()`, `vchiq_release_service()`, and debugfs helper getters.
- `vchiq_platform_init()` performs DMA/shared-slot/IRQ/firmware setup.

## Control Flow
Driver init registers the custom VCHIQ bus, then registers the platform driver. Probe gets Raspberry Pi firmware, allocates management state, initializes VCHIQ platform memory, registers the char device, initializes debugfs, and registers a `bcm2835-audio` VCHIQ child device. Platform init sets a 32-bit DMA mask, allocates coherent slot and fragment memory, initializes slot zero/core state, maps doorbell registers, requests the IRQ, and sends the slot base to firmware with `RPI_FIRMWARE_VCHIQ_INIT`. Doorbell interrupts clear `BELL0` and poll remote events. Kernel clients initialize instances, connect, add/open services, queue bulk transfers, and shut down through exported wrappers over the core.

## Dependencies
The file depends on DMA mapping, platform devices, interrupts, OF matching, Raspberry Pi firmware property calls, VCHIQ core/bus/debugfs headers, and kernel thread/completion primitives.

## Integration Points
It binds to `brcm,bcm2835-vchiq` and `brcm,bcm2836-vchiq`, registers the `vchiq-bus`, creates the optional `/dev/vchiq` path via `vchiq_register_chrdev()`, initializes debugfs, and registers firmware-backed child services such as `bcm2835-audio`.

## Risks
Firmware and kernel must agree on the shared slot layout and bus address width. Bulk waiter retry logic is sensitive to signals and per-pid saved waiters. Use-count accounting drives suspend-related behavior and can warn or block if services fail to balance use/release calls. Probe failure after partial initialization must unwind threads and registered interfaces.

## Test/Build Signals
Build requires `CONFIG_BCM2835_VCHIQ`, DMA support, and Raspberry Pi firmware interfaces. Runtime signals include successful firmware channelbase initialization, registered `vchiq-bus`, `/dev/vchiq` when enabled, debugfs state output, doorbell IRQ activity, and child driver probe for `bcm2835-audio`.
