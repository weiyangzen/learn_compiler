# Research: sources/linux/drivers/net/wireless/ti/wlcore/io.h

## Purpose
`io.h` declares and inlines the wlcore IO access layer. It defines hardware partition register addresses, raw bus read/write helpers, translated memory/register access helpers, power control wrappers, interrupt wrappers, and partition programming declarations.

## Important APIs and Data Structures
- Partition register constants include `HW_PARTITION_REGISTERS_ADDR`, `HW_PART0_*`, `HW_PART1_*`, `HW_PART2_*`, and `HW_PART3_*`.
- Raw IO helpers are `wlcore_raw_write()`, `wlcore_raw_read()`, `wlcore_raw_read32()`, and `wlcore_raw_write32()`.
- Translated IO helpers are `wlcore_read()`, `wlcore_write()`, `wlcore_read32()`, `wlcore_write32()`, `wlcore_read_reg()`, `wlcore_write_reg()`, `wlcore_read_data()`, and `wlcore_write_data()`.
- `wlcore_read_hwaddr()` converts a firmware-internal address through `wl->ops->convert_hwaddr()` before normal translation.
- `wl1271_power_on()` and `wl1271_power_off()` call optional bus power hooks and maintain `WL1271_FLAG_GPIO_POWER`.
- Declarations expose interrupt helpers, IO reset/init, address translation, partition programming, block size setup, and `wl1271_tx_dummy_packet()`.

## Control Flow
Raw read/write helpers first reject IO if `WL1271_FLAG_IO_FAILED` is set or if the device is in ELP and the access is not to `HW_ACCESS_ELP_CTRL_REG`. They call the bus `if_ops->read/write()` callback and mark `WL1271_FLAG_IO_FAILED` on errors while the device is not off.

Translated helpers call `wlcore_translate_addr()` or table lookup via `wl->rtable[]`, then dispatch to raw helpers. 32-bit helpers serialize through `wl->buffer_32` and convert endian values. Power helpers avoid duplicate power-off work and set/clear the GPIO power flag only when the bus callback succeeds.

## Dependencies
The header includes Linux IRQ return types and depends on `struct wl1271`, wlcore flags/states, bus interface callbacks, register table entries, hardware operation callbacks, endian helpers, and partition structures from `wlcore.h`.

## Integration Points
`cmd.c`, `event.c`, `debugfs.c`, `init.c`, and chip-specific code use these helpers for all firmware memory/register access. The IO-failed flag affects recovery behavior across the driver. Runtime PM and power management paths pair with `wl1271_power_on/off()` and ELP access rules.

## Risks
Inline helpers assume callers hold the correct mutex/runtime-PM/device-awake context except for the ELP control exception. `wl->buffer_32` is shared state, so callers need existing wlcore serialization. Marking `WL1271_FLAG_IO_FAILED` turns later IO into `-EIO`, so transient bus errors propagate into recovery-sensitive paths. Raw helpers bypass address translation and must only be used with physical target addresses.

## Test and Build Signals
Compilation validates inline access against the wlcore core struct and bus callback table. Runtime signals include clean command/event IO, correct partitioned address access, expected `-EIO` behavior after injected bus failures, proper GPIO power flag transitions, and no warnings for ELP-incompatible access during suspend/power-save paths.
