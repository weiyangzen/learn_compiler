# Research: sources/linux/drivers/net/can/ctucanfd/ctucanfd_platform.c

## Purpose
`ctucanfd_platform.c` is the OF/platform wrapper for CTU CAN FD IP cores in FPGA or SoC integrations. It maps the device resource, obtains an IRQ, and delegates all CAN netdevice setup to `ctucan_probe_common()`.

## Important APIs/data structures
- `ctucan_platform_set_drvdata()` stores the created netdevice on the platform device.
- OF compatible strings are `"ctu,ctucanfd-2"` and `"ctu,ctucanfd"`.
- PM ops are `SIMPLE_DEV_PM_OPS(ctucan_platform_pm_ops, ctucan_suspend, ctucan_resume)`.

## Control flow
Probe uses managed platform MMIO mapping, fetches IRQ zero, assumes four TX buffers, and calls common probe with clock rate zero so the common code reads the device clock. Remove unregisters the CAN device, disables runtime PM, removes NAPI, and frees the CAN netdevice.

## Dependencies
- Depends on the common CTU driver API in `ctucanfd.h`.
- Requires OF and platform-device infrastructure.
- Relies on common probe to acquire the clock through `devm_clk_get()` when `can_clk_rate` is zero.

## Integration points
- Device tree matching binds hardware to this driver.
- `ctucan_probe_common()` sets up netdev operations, CAN timing, endian detection, runtime PM, and NAPI.
- Platform PM uses shared suspend/resume helpers.

## Risks
- TX buffer count is hard-coded to four with a comment noting future DT property support.
- Remove assumes platform driver data is a valid netdevice.
- Runtime PM is enabled by common probe because this wrapper passes `pm_enable_call = 1`.

## Test/build signals
- Build with `CONFIG_CAN_CTUCANFD_PLATFORM` requires OF and MMIO support.
- Runtime signals include successful resource mapping, valid IRQ, clock lookup, CTU signature detection, and a registered CAN netdevice.
