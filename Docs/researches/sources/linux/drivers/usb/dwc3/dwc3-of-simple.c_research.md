# Research: sources/linux/drivers/usb/dwc3/dwc3-of-simple.c

## Purpose
`dwc3-of-simple.c` is a generic OF wrapper for simple DWC3 integrations. It handles reset arrays, arbitrary clocks, child device population, and basic runtime/system PM for platforms that do not need a custom glue driver.

## Important APIs/data structures
`struct dwc3_of_simple` stores the device, bulk clock array, reset array, clock count, and a `need_reset` flag. `dwc3_of_simple_probe()` performs setup. `__dwc3_of_simple_teardown()` centralizes remove and shutdown cleanup. Runtime PM toggles clocks, and system PM conditionally asserts/deasserts reset for platforms that need it.

## Control flow
Probe allocates state, marks Rockchip RK3399 as needing reset around system sleep, gets optional exclusive reset array, deasserts resets, gets/enables all clocks, populates OF children, then enables runtime PM and takes an active reference. Remove and shutdown both depopulate children, disable/free clocks, assert and put resets, and mark runtime PM suspended. Runtime suspend disables clocks; runtime resume enables them. System suspend/resume only toggles resets when `need_reset` is set.

## Dependencies
Depends on OF platform population, reset control arrays, clock bulk APIs, runtime PM, and platform driver matching.

## Integration points
Compatible strings include Rockchip RK3399, Spreadtrum SC9860, Allwinner H6, HiSilicon variants, and Intel Keem Bay. The wrapper is solely a parent for child DWC3 nodes and relies on the core child to consume its own properties.

## Risks
This driver assumes clocks and resets are sufficient for all listed platforms. Shutdown uses the same teardown as remove, so paths must tolerate being called during late system shutdown. `pm_runtime_get_sync()` return is not checked after enabling runtime PM, so failures would not abort probe.

## Test/build signals
Build requires OF, reset, clock, PM runtime, and DWC3 core support. Runtime signals include successful child creation, all-clocks enable/disable, reset behavior on RK3399 suspend/resume, and clean shutdown without double-freeing clock or reset resources.
