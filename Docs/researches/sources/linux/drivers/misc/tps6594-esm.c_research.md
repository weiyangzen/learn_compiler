# Research: sources/linux/drivers/misc/tps6594-esm.c

## Purpose
`tps6594-esm.c` enables and monitors the SoC Error Signal Monitor function for TI TPS6594/TPS6593/LP8764 PMIC family devices. It configures ESM registers, requests named IRQs, and reports detected ESM errors.

## Important APIs/Data Structures
The driver is a platform child of the TPS6594 MFD and uses `struct tps6594` from the parent for regmap access. Main functions are `tps6594_esm_probe()`, `tps6594_esm_remove()`, `tps6594_esm_isr()`, and sleep PM callbacks.

## Control Flow
Probe reads PMIC revision and rejects revision 1 because the ESM GPIO is unavailable. It iterates platform resources, resolves each resource name to an IRQ, and requests a threaded IRQ. It then enables ESM SoC mode/driver bits, starts ESM, enables runtime PM, and takes a runtime PM reference. Remove stops ESM, clears configuration bits, drops the runtime PM reference, and disables runtime PM. Suspend stops ESM and drops runtime PM; resume restores runtime PM and restarts ESM.

## Dependencies
The driver depends on the TPS6594 MFD parent, regmap bit operations, platform resources with named IRQs, threaded IRQ support, and runtime/sleep PM.

## Integration Points
It integrates as the `tps6594-esm` platform child and relies on the parent regmap and resource table. IRQ resource names are used both for lookup and diagnostic messages. PM hooks coordinate ESM start/stop with system sleep.

## Risks
The ISR loops over resources and calls `platform_get_irq_byname()` during interrupt handling, which may be heavier than caching IRQ numbers. Runtime PM return values from `pm_runtime_get_sync()`/`put_sync()` are not checked. Remove jumps to PM cleanup even if stop/unconfigure fails, leaving possible hardware state uncertainty.

## Test/Build Signals
Build requires TPS6594 MFD headers, regmap, platform, IRQ, and PM support. Runtime signals include revision 1 rejection, successful IRQ requests for all named resources, ESM mode/start bits set on probe and cleared on remove/suspend, restart on resume, and error messages when ESM IRQs fire.
