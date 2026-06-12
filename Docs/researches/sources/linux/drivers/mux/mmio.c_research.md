# Research: sources/linux/drivers/mux/mmio.c

## Purpose
This platform driver exposes one or more mux controllers backed by MMIO or parent regmap bitfields. Each field is a mux state register slice whose numeric value selects the active path.

## Important APIs/Data Structures
- `struct mux_mmio` stores per-controller `regmap_field` handles and saved suspend states.
- `mux_mmio_set()` writes a selected state into the controller's bitfield.
- `mux_mmio_get()` reads a bitfield for suspend state preservation.
- `mux_mmio_regmap_cfg` describes direct MMIO as 32-bit registers with stride 4.

## Control Flow
Probe obtains a regmap from a syscon parent for `mmio-mux`, from an ioremap-backed regmap for `reg-mux`, or from the parent device. It parses `mux-reg-masks` pairs into register/mask bitfields, validates contiguous masks, allocates regmap fields, derives state counts from field width, applies optional `idle-states`, and registers the mux chip. Noirq suspend records hardware values; noirq resume restores them.

## Dependencies
The file depends on OF, platform resources, syscon, regmap/regmap-field, bit operations, PM sleep helpers, and mux provider APIs.

## Integration Points
Firmware provides `compatible = "mmio-mux"` or `"reg-mux"` plus `mux-reg-masks` and optional `idle-states`. Consumers use normal mux phandles, while system suspend/resume uses the driver's PM ops.

## Risks
Invalid or non-contiguous masks are rejected because field extraction uses `ffs()`/`fls()` and `GENMASK()`. State count uses `1 << bits`, so unusually wide fields can overflow an `int`-sized shift. Suspend restore assumes regmap writes remain valid in noirq resume ordering.

## Test/Build Signals
Build requires `CONFIG_MUX_MMIO`, OF, and selected `REGMAP_MMIO`. Runtime test signals are probe errors for missing `mux-reg-masks`, invalid masks, regmap acquisition failures, and suspend/resume restore errors.
