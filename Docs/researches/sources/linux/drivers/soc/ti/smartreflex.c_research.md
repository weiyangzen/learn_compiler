# Research: sources/linux/drivers/soc/ti/smartreflex.c

## Purpose
Implements the OMAP SmartReflex voltage-control driver, coordinating SmartReflex hardware modules with a registered class driver to perform adaptive voltage scaling using error-generator or min/max/average modes.

## Important APIs/Data Structures
Public APIs include `sr_configure_errgen`, `sr_disable_errgen`, `sr_configure_minmax`, `sr_enable`, `sr_disable`, `sr_register_class`, `omap_sr_enable`, `omap_sr_disable`, and `omap_sr_disable_reset_volt`. Key structures come from `linux/power/smartreflex.h`, including `struct omap_sr`, `struct omap_sr_class_data`, `struct omap_sr_data`, and `struct omap_sr_nvalue_table`.

## Control Flow
Probe consumes platform data, maps the SmartReflex MMIO block, prepares the functional clock, initializes per-instance tuning data, adds the module to `sr_list`, performs late IRQ setup if a class driver is already registered, and creates debugfs controls. A class driver later registers callbacks, causing late init for all instances. Enable selects the OPP voltage row, configures hardware through the class callback, writes N-value reciprocal, and sets `SRENABLE`; disable waits for hardware disable acknowledgement and clears interrupts according to IP version.

## Dependencies
Depends on platform data rather than pure DT properties, SmartReflex register definitions and voltage-domain helpers from `linux/power/smartreflex.h`, clocks, optional IRQs, runtime PM, debugfs, and late initcall platform-driver registration.

## Integration Points
SmartReflex class drivers register through `sr_register_class` and provide enable/disable/configure/notify behavior. OMAP voltage code calls `omap_sr_enable` and related disable functions by voltage domain. Debugfs exposes autocomp and tuning values under `smartreflex/<name>`.

## Risks
Register modification must avoid accidentally clearing write-one-to-clear status bits, which is why `sr_modify_reg` special-cases error-status registers. Class-driver registration order is two-phase and failures remove instances from the global list. Clock enable/disable and `sr->enabled` state must stay balanced; invalid N-value tables prevent reliable voltage compensation.

## Test/Build Signals
Build with OMAP SmartReflex, voltage-domain support, clocks, and debugfs. Runtime signals include SmartReflex probe logs, debugfs entries, successful class registration, interrupts delivered to class notify callbacks when requested, enable/disable without timeout warnings, and correct behavior for both SR type V1 and V2 platforms.
