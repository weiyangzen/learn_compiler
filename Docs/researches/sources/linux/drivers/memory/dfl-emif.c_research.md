# Research: sources/linux/drivers/memory/dfl-emif.c

## Purpose
This DFL driver exposes Intel FPGA EMIF private-feature status and memory-clear controls through sysfs. It supports up to eight memory interfaces, hides attributes for absent channels, and distinguishes revision 0 clear controls from later capability-only revisions.

## Important APIs/Data Structures
`struct dfl_emif` stores the device, mapped feature MMIO base, and a spinlock serializing access to the shared `EMIF_CTRL` register. `struct emif_attr` extends `device_attribute` with a status bit shift and channel index. Macro-generated attributes create `infN_init_done`, `infN_cal_fail`, and revision-0-only `infN_clear` entries. Register fields include `EMIF_STAT`, `EMIF_CTRL`, and `EMIF_CAPABILITY_BASE`.

## Control Flow
Probe allocates state, maps the DFL feature resource, initializes the lock, and attaches driver data. Sysfs status reads fetch `EMIF_STAT` with `readq()` and test the indexed bit. A write of `1` to `infN_clear` reads `EMIF_CTRL`, clears all write-only clear-enable bits from the read value, sets the selected channel bit, writes it under the spinlock, then polls `EMIF_STAT` until the channel's clear-busy bit drops or times out.

## Dependencies
The driver depends on the DFL bus, 64-bit MMIO accessors, `readq_poll_timeout()`, `GENMASK_ULL`, `FIELD_GET`, and sysfs attribute groups. `dfl_emif_visible()` uses `to_dfl_dev()` and the DFL revision to interpret capability bits.

## Integration Points
It binds to `{ FME_ID, FME_FEATURE_ID_EMIF }` and publishes its attributes as device groups through the DFL driver structure. Channel presence comes from the capability/control register bitmap, so sysfs shape follows hardware configuration.

## Risks
Revision-specific aliasing of capability and control at the same offset is subtle. Clear-enable bits are write-only, so preserving unrelated control bits while forcing clear bits to zero is important. Timeout handling reports failure but cannot roll back a clear operation already launched.

## Test/Build Signals
Build requires DFL headers and 64-bit non-atomic access helpers. Runtime checks should verify sysfs visibility per channel, absence of `_clear` on revisions greater than zero, successful clear polling, and no lockdep issues during concurrent clear writes.
