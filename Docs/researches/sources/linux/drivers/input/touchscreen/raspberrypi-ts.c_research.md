# Research: sources/linux/drivers/input/touchscreen/raspberrypi-ts.c

## Purpose
`raspberrypi-ts.c` implements a Raspberry Pi firmware-backed multitouch input driver. Instead of talking directly to a touchscreen controller, it allocates a coherent memory page, gives its DMA address to the Raspberry Pi firmware with `RPI_FIRMWARE_FRAMEBUFFER_SET_TOUCHBUF`, and polls the firmware-updated register image at about 60 Hz.

## Important APIs/Data Structures
The main state is `struct rpi_ts`, which holds the platform device, input device, parsed touchscreen properties, firmware register mapping, DMA address, and a bitmask of currently known contact IDs. `struct rpi_ts_regs` mirrors the firmware touch buffer layout: mode, gesture, point count, and up to ten `rpi_ts_touch` coordinate records. The driver uses `devm_rpi_firmware_get()`, `rpi_firmware_property()`, `dma_alloc_coherent()`, `input_mt_init_slots()`, `input_setup_polling()`, and `touchscreen_report_pos()`.

## Control Flow
`rpi_ts_probe()` finds the parent firmware node, gets the firmware handle, allocates a coherent page, registers cleanup through `devm_add_action_or_reset()`, and passes the physical touch buffer address to firmware. It then creates a direct multitouch input device, sets default 800x480 axes, parses touchscreen properties, initializes ten MT slots, configures polling, and registers the input device. `rpi_ts_poll()` copies the firmware buffer, invalidates `num_points` by writing `99`, reports active contacts for firmware DOWN or CONTACT event types, marks previously known but now missing IDs inactive, and syncs the MT frame.

## Dependencies
The driver depends on the BCM2835 Raspberry Pi firmware interface, coherent DMA allocation, OF platform binding `raspberrypi,firmware-ts`, and the input multitouch core. It has no IRQ path and no explicit runtime PM; the polling input core drives sampling.

## Integration Points
Integration is through a platform driver named `raspberrypi-ts`, the OF match table, the firmware property mailbox, and the Linux input subsystem. Device tree touchscreen properties can transform coordinates via `touchscreen_parse_properties()`. The coherent buffer is shared with GPU firmware, making the firmware ABI the key external contract.

## Risks
The driver trusts firmware point count and IDs to fit the supported ten-slot range; malformed firmware data could make slot state inaccurate. The invalidate protocol is timing-sensitive: a stale `num_points` value of `99` or an empty frame with no known IDs suppresses reports. The DMA address is cast to `u32`, so the platform must provide a firmware-addressable buffer below the expected range. No pressure or area data is reported even though fields exist.

## Test/Build Signals
Build coverage should include `CONFIG_TOUCHSCREEN_RASPBERRYPI_FW` and Raspberry Pi firmware support. Runtime signals are successful `rpi_firmware_property()` completion, input registration, and evtest/libinput visibility of up to ten multitouch slots. A useful smoke test is verifying release events after removing one finger while other contacts remain, because that exercises `known_ids` bookkeeping.
