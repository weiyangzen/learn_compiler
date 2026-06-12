# Research: sources/linux/drivers/usb/cdns3/cdns3-starfive.c

## Purpose
This file is the StarFive JH7110 glue layer for Cadence CDNS3. It programs syscon USB mode bits, controls clocks and resets, populates child devices, and provides runtime/system PM for the wrapper.

## Important APIs and Data Structures
`struct cdns_starfive` stores the device, syscon regmap, reset array, clock bulk array, clock count, and syscon offset for USB mode. Register masks configure host/device straps, host suspend control, suspend bypass, PLL enable, and reference-clock mode. The platform driver matches `starfive,jh7110-usb`.

## Control Flow
Probe resolves `starfive,stg-syscon` with an offset argument, obtains all clocks and exclusive reset controls, programs common USB misc bits, straps host or peripheral mode based on `dr_mode`, enables clocks, deasserts resets, populates child devices, marks wake-capable, and enables runtime PM. Remove resumes the wrapper, unregisters child platform devices, disables runtime PM, asserts resets, disables clocks, and clears driver data. Runtime PM gates clocks, while system sleep fully asserts/deasserts resets through helper functions.

## Dependencies
The file depends on devicetree, syscon/regmap, clock bulk APIs, reset-controller APIs, `usb_get_dr_mode()`, platform-device child population, and PM helpers.

## Integration Points
The populated child nodes bind to the generic Cadence platform driver. The syscon strap selects whether the downstream Cadence core should operate as host or peripheral, while `dr_mode` in devicetree provides policy.

## Risks
Incorrect syscon offset or strap bits can select the wrong USB role before the child controller probes. Runtime suspend disables only clocks, while system suspend asserts reset, so child drivers must tolerate those power-state transitions. Probe obtains all clocks without named filtering, making devicetree clock order and completeness important.

## Test and Build Signals
Build coverage requires `USB_CDNS3_STARFIVE` with `ARCH_STARFIVE` or `COMPILE_TEST`. Runtime signals include successful syscon lookup, clock enable, reset deassertion, child CDNS3 probe, correct role strap for host and peripheral `dr_mode`, runtime clock gating, and clean child removal before reset assertion.
