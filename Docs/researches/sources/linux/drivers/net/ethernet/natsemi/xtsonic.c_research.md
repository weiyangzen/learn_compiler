# Research: sources/linux/drivers/net/ethernet/natsemi/xtsonic.c

## Purpose
`xtsonic.c` is the Xtensa XT2000 platform driver for the onboard SONIC Ethernet controller. It provides XT2000-specific MMIO register access, platform resource probing, IRQ management, MAC address extraction from the SONIC CAM, and integration with the shared SONIC core.

## Important APIs/Data Structures
The file defines `SONIC_READ()` and `SONIC_WRITE()` as volatile 32-bit MMIO accesses masked to 16 bits. It overrides `SONIC_RBSIZE` to 1524 for the XT2000 32-bit application note behavior. `known_revisions` identifies supported SONIC silicon. `xtsonic_netdev_ops` binds the platform driver's open/close functions and shared core TX/RX/stats/multicast/timeout helpers.

## Control Flow
`xtsonic_probe()` obtains memory and IRQ resources from the platform device, allocates a netdev with `struct sonic_local`, records the device for DMA, stores base address and IRQ, and calls `sonic_probe1()`. `sonic_probe1()` reserves the memory region, verifies the silicon revision, resets and configures the SONIC, reads the MAC address from CAM entries initialized by firmware, sets 32-bit DMA mode, allocates shared descriptors, installs netdev operations, and clears tally counters. Probe then logs device identity, initializes message level, and registers the netdev.

Open requests the IRQ and calls `sonic_open()`. Close calls `sonic_close()` and frees the IRQ. Remove unregisters the netdev, frees coherent descriptors, releases the memory region, and frees the netdev.

## Dependencies
The file depends on the platform device resource model, Xtensa board environment, DMA mapping, Linux netdev APIs, and `sonic.h`/`sonic.c`. It declares external XT board NVRAM helpers, but the implemented MAC path reads from CAM rather than calling them. Register access assumes the platform resource is directly usable as the SONIC base address.

## Integration Points
The platform driver name is `xtsonic`, and `module_platform_driver()` registers it. The shared core is integrated by including `sonic.c` after defining register access macros. Netdev operations are published through `register_netdev()`, while platform state is stored with `platform_set_drvdata()`.

## Risks
`sonic_probe1()` returns `-ENODEV` on unknown silicon revision without releasing the memory region in that branch, so resource lifetime is sensitive to probe failure paths. MAC extraction assumes firmware has already initialized the CAM. The driver uses 32-bit DMA unconditionally after revision detection, so hardware or firmware mismatches would affect descriptor layout. Coherent descriptor freeing must use the same overridden `SONIC_RBSIZE` and bus scale assumptions as allocation.

## Test/Build Signals
Build signals include successful Xtensa/platform compilation and shared SONIC inclusion. Runtime signals include platform resources present, revision `0x0101` accepted, memory region reservation, valid MAC read from CAM, successful netdev registration, IRQ request success on open, and clean unregister/free/release on remove.
