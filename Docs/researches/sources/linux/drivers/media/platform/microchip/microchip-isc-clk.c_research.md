# Research: sources/linux/drivers/media/platform/microchip/microchip-isc-clk.c

## Purpose
This file registers ISC-generated clocks with the common clock framework. It manages clock parent selection, divider programming, enable/disable, status polling, and cleanup for ISC MCK and optional ISPCK.

## Important APIs/data structures
The main data structure is `struct isc_clk`, embedded in `struct isc_device`. `isc_clk_ops` implements prepare/unprepare, enable/disable, is_enabled, recalc_rate, determine_rate, set/get parent, and set_rate. Exported APIs are `microchip_isc_clk_init` and `microchip_isc_clk_cleanup`.

## Control flow
Clock registration reads parent clocks from the device tree, creates one `clk_hw` per supported ISC clock, and adds an OF clock provider for MCK. Prepare resumes runtime PM and waits for clock stability. Enable writes divider and parent selection to `ISC_CLKCFG`, then enables the selected clock and checks `ISC_CLKSR`. Cleanup removes the provider and unregisters all successfully registered clocks.

## Dependencies
The code depends on the common clock framework, OF clock parent descriptions, regmap access to ISC clock registers, runtime PM, and register definitions in `microchip-isc-regs.h`.

## Integration points
SAMA5D2 enables both MCK and mandatory ISPCK; SAMA7G5 skips ISPCK by setting `ispck_required` false. Sensor or internal consumers can obtain the clock provider exposed by this driver.

## Risks
Parent count must be between one and three, and ISPCK limits parent use to two when more are listed. Rate selection rounds against all parents and dividers, so requested pixel clocks may not be exact. The clock ops table has a duplicated `.disable` initializer, harmless in C but worth cleanup for readability.

## Test/build signals
Build requires common ISC support. Runtime signals include successful clock provider registration, stable `ISC_CLKSR_SIP` polling, expected enable status bits, correct rounded rates, and clean unregister on driver removal.
