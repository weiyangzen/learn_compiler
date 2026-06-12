# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_log.h

## Purpose
This header defines lightweight logging macros and log-level constants for the usNIC driver.

## Important APIs/Data Structures
It declares external `usnic_log_lvl`, defines levels `NONE`, `ERR`, `INFO`, and `DBG`, and provides `usnic_dbg`, `usnic_info`, and `usnic_err` macros built on `usnic_printk`.

## Control Flow
Each macro checks `usnic_log_lvl` before printing. `usnic_printk` prefixes messages with driver name, function, and line number.

## Dependencies
It includes `usnic.h` for `DRV_NAME` and relies on kernel `printk`, `KERN_INFO`, `KERN_ERR`, and `unlikely` being available in including translation units.

## Integration Points
Nearly every usNIC source file includes this header for diagnostics. `usnic_ib_main.c` defines `usnic_log_lvl` as a module parameter.

## Risks
Because the macros expand directly, formatting mistakes appear at call sites. High debug logging can be noisy in hot paths such as CQ/QP/resource operations. The macros assume kernel logging symbols are already available.

## Test/Build Signals
Build signal is successful macro expansion across the usNIC driver. Runtime signal is controllable logging through the `usnic_log_lvl` module parameter.
