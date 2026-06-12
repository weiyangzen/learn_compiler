# Research: sources/linux/drivers/gpu/host1x/hw/host1x01.c

## Purpose
Instantiates the shared host1x hardware helper code for host1x01 (Tegra20/Tegra30) by selecting register headers and setting `HOST1X_HW`.

## Important APIs/data structures
Exports `host1x01_init(struct host1x *host)`, which assigns channel, CDMA, pushbuffer, syncpoint, interrupt, and debug operation tables.

## Control flow
The file includes `host1x01_hardware.h`, defines `HOST1X_HW 1`, includes the shared `cdma_hw.c`, `channel_hw.c`, `debug_hw.c`, `intr_hw.c`, and `syncpt_hw.c`, then wires the resulting static operation tables into the host instance.

## Dependencies
Depends on the generation-specific hardware header plus the shared generic hardware implementation files and `dev.h` operation-table definitions.

## Integration points
Called through the matching `host1x_info.init` entry in `dev.c` after device-tree compatible matching.

## Risks
The include-based instantiation pattern means macro order is critical. A wrong hardware header or `HOST1X_HW` value would compile valid code against incorrect register layouts.

## Test/build signals
Build signal is successful compilation of the host1x01 object and all included shared helpers. Runtime signal is successful probe on Tegra20/Tegra30 compatible devices.
