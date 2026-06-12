# Research: sources/linux/drivers/bus/imx-weim.c

## Purpose
Configures the i.MX WEIM/EIM external memory bus timing and optional burst-clock behavior from device tree, then instantiates child devices mapped behind the bus.

## Important APIs/data structures
- `struct imx_weim_devtype`: per-SoC WEIM geometry and optional WCR feature bits.
- `struct cs_timing` / `struct cs_timing_state`: remember applied per-chipselect timing to detect conflicts.
- `struct weim_priv`: mapped base plus timing state cache.
- `imx_weim_gpr_setup()`: programs the IOMUXC GPR chipselect geometry from DT `ranges`.
- `weim_timing_setup()`: parses `fsl,weim-cs-timing` and writes CS timing registers.
- `weim_parse_dt()`: processes global burst-clock properties and all child nodes.
- `of_weim_notify()`: OF-dynamic notifier to apply timing and create/destroy devices as DT nodes are added or removed at runtime.

## Control flow
- Probe allocates state, maps the register block, enables the bus clock, and parses DT.
- DT parsing:
  - optionally programs GPR chipselect sizing for i.MX50-style variants
  - optionally enables burst clock and continuous burst clock if the SoC supports them
  - iterates child nodes, applying timing from `fsl,weim-cs-timing`
  - tracks whether at least one child was configured, then populates platform children
- `weim_timing_setup()` reads a child's timing array, extracts each chipselect from the `reg` property, rejects conflicting timing reprogramming for an already-configured CS, and writes the timing registers.
- If OF dynamic reconfiguration is enabled, a notifier mirrors the same timing and child-device creation/destruction for live DT changes.

## Dependencies
- Device-tree parsing, platform population, OF dynamic notifier support.
- Optional syscon/regmap access to IOMUXC GPR.
- Clock framework for bus-clock enable.
- Direct MMIO writes for WEIM timing registers.

## Integration points
- Child external-memory devices are instantiated only after bus timing is configured.
- SoC match data chooses chipselect count/register layout and available WCR features.
- Dynamic OF support integrates with `fw_devlink` by clearing the not-device flag before creating child devices.

## Risks
- Misconfigured `ranges`, `reg`, or `fsl,weim-cs-timing` properties prevent device creation or silently warn per child.
- Timing conflicts across multiple child nodes sharing a chipselect are detected and rejected.
- Burst-clock properties are SoC-specific; unsupported combinations return `-EINVAL`.
- Runtime OF reconfiguration is more complex than static probe and can fail to find expected platform devices.

## Test/build signals
- Probe logs `"Driver registered."` on success.
- Dynamic-OF support is conditionally compiled and warns if notifier registration fails.
- Practical validation is successful child-device creation and correct behavior of attached WEIM peripherals under their configured timings.
