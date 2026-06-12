# Research: sources/linux/drivers/regulator/stm32-vrefbuf.c

## Purpose
This file implements the STM32 VREFBUF regulator driver. It exposes the internal voltage reference buffer as a selectable-voltage regulator with four supported output voltages and runtime power management for its clock.

## Important APIs and Data Structures
`struct stm32_vrefbuf` stores the MMIO base, clock, and device pointer. `stm32_vrefbuf_voltages` provides the voltage table matching the hardware VRS selector. `stm32_vrefbuf_regu` is the regulator descriptor with table-backed voltage listing, a 1 ms off-on delay, and ops for enable, disable, status, and selector access. Runtime PM callbacks gate the clock.

## Control Flow
Probe allocates state, maps the I/O resource, gets the clock, enables runtime PM, prepares the clock, registers the regulator, and drops into autosuspend. Enable resumes the device, clears high-impedance, sets `ENVR`, polls the `VRR` ready bit for up to 10 ms, and disables the output again if startup times out. Disable clears `ENVR`. Voltage selector get/set resume the device, read or update the VRS field, and autosuspend afterward. Remove unregisters the regulator and tears down clock/runtime PM state.

## Dependencies
The driver depends on platform resources, MMIO helpers, `readl_poll_timeout()`, clocks, runtime PM, OF regulator parsing, and the regulator framework. The supported compatible is `st,stm32-vrefbuf`.

## Integration Points
Device tree supplies the VREFBUF node and regulator constraints. Consumers request the `vref` regulator supplied by `vdda`. Runtime PM integrates clock usage with regulator operations so the peripheral clock is only enabled around accesses.

## Risks
The driver uses non-devm `regulator_register()` and manual cleanup, so remove and probe error paths must stay correct. Register access requires runtime PM resume; failures propagate to regulator operations. Voltage selection while enabled changes the VRS field directly, so board constraints should prevent unsafe transitions.

## Test and Build Signals
Build should include clock, runtime PM, platform, OF, and regulator support. Runtime testing should cover all four voltage selectors, enable success with VRR polling, enable timeout rollback to high-impedance, disable, autosuspend clock gating, remove cleanup, and system sleep runtime-PM force suspend/resume.
