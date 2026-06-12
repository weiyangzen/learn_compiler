# Research: sources/linux/drivers/soc/microchip/mpfs-sys-controller.c

## Purpose
This driver provides a mailbox-backed client for the PolarFire SoC system controller and exposes helper APIs to child drivers that need blocking MSS service transactions or bitstream flash access.

## Important APIs/Data Structures
`struct mpfs_sys_controller` owns the mailbox client/channel, transaction completion, optional `mtd_info` flash pointer, and `kref` consumer tracking. Exported APIs are `mpfs_blocking_transaction()`, `mpfs_sys_controller_get_flash()`, and `mpfs_sys_controller_get()`. `struct mpfs_syscon_config` selects child platform-device arrays for MPFS and PIC64GX variants.

## Control Flow
Probe allocates the controller, optionally resolves `microchip,bitstream-flash`, sets up the mailbox client with a 30 second timeout, requests channel 0, initializes completion and kref, stores drvdata, and registers variant-specific subdevices. `mpfs_blocking_transaction()` serializes calls with a global mutex, sends the mailbox message, and waits for the RX callback completion. Remove drops the controller reference and frees the mailbox channel when the final consumer releases it.

## Dependencies
The file depends on mailbox client APIs, MTD lookup by OF node, platform devices, completions, krefs, mutexes, and the public `soc/microchip/mpfs.h` message definitions. Kconfig requires `POLARFIRE_SOC_MAILBOX` and `MTD`.

## Integration Points
The system controller creates `mpfs-rng`, `mpfs-generic-service`, and, on MPFS, `mpfs-auto-update` child devices. Child drivers call `mpfs_sys_controller_get()` on their parent relationship and then use the exported transaction and flash helpers. OF compatibles choose between `microchip,mpfs-sys-controller` and `microchip,pic64gx-sys-controller`.

## Risks
The system controller only interrupts on successful service completion, so timeout handling returns `-EBADMSG` and relies on the caller's response status for detail. The global transaction mutex serializes all callers, which is safe but can bottleneck long services such as image authentication. Reference handling depends on children using the devm action installed by `mpfs_sys_controller_get()`.

## Test/Build Signals
Build with `CONFIG_POLARFIRE_SOC_SYS_CTRL=y/m`. Runtime validation should test mailbox request failure, optional flash phandle absence, child device registration, successful and failing service transactions, and consumer reference release during module removal.
