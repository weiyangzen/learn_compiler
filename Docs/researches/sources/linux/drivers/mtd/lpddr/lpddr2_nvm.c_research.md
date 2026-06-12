# Research: sources/linux/drivers/mtd/lpddr/lpddr2_nvm.c

## Purpose
`lpddr2_nvm.c` implements an MTD platform driver for LPDDR2-NVM PCM memory. It exposes memory-like read/write/erase/lock operations while using the LPDDR2 overlay window to issue device commands.

## Important APIs/Data Structures
`struct pcm_int_data` stores memory-controller registers and bus width. `lpddr2_nvm_mtd_info` seeds the `mtd_info` operation table with `_read`, `_write`, `_erase`, `_unlock`, and `_lock`. Core helpers include `ow_enable()`, `ow_disable()`, `lpddr2_nvm_do_op()`, `lpddr2_nvm_do_block_op()`, and `lpddr2_nvm_pfow_present()`.

## Control Flow
`lpddr2_nvm_probe()` allocates map, MTD, and controller data; maps the memory resource and controller register resource; initializes `map_info` through `simple_map_init()`; checks the PFOW string; then registers the MTD device. Reads are direct `map_copy_from()` operations under a global mutex. Writes enable the overlay window, choose single-word overwrite for unaligned starts or buffered overwrite for aligned chunks, update `retlen`, and disable the window. Erase, lock, and unlock iterate block-sized commands through `lpddr2_nvm_do_block_op()`.

## Dependencies
The file depends on platform resources, MTD map helpers, partition registration, and ARM relaxed MMIO access. It uses `simple_map_init()` from the map layer and `mtd_device_register()`.

## Integration Points
It registers as platform driver `lpddr2_nvm`. Platform firmware must provide two memory resources: the NVM aperture and controller registers.

## Risks
`lpddr2_nvm_do_op()` busy-waits indefinitely until status bits match, so a hung device can stall. Probe uses `pdev->dev.init_name` for names, which may be absent on some devices. Remove calls `mtd_device_unregister(dev_get_drvdata())`, but probe does not visibly set driver data in this file.

## Test/Build Signals
Build is gated by `CONFIG_MTD_LPDDR2_NVM` and ARM. Runtime success is visible through PFOW recognition and MTD registration; failure logs include "device not recognized" and resource mapping errors.
