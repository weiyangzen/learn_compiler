# Research: sources/linux/drivers/devfreq/imx-bus.c

## Purpose
`imx-bus.c` is a generic i.MX bus devfreq driver that exposes a bus clock as a userspace-controlled devfreq device backed by an OPP table, with optional registration of a matching interconnect provider child device.

## Important APIs/data structures
- `struct imx_bus`: embeds the devfreq profile, devfreq handle, controlled clock, and optional ICC child platform device.
- Device callbacks:
  - `imx_bus_target()`
  - `imx_bus_get_cur_freq()`
  - `imx_bus_exit()`
- Setup helper:
  - `imx_bus_init_icc()`

## Control flow
- Probe allocates `struct imx_bus`, fetches the managed clock without forcing it on, loads the OPP table from DT, fills a minimal profile, and registers a devfreq device using the `userspace` governor.
- `imx_bus_target()` resolves the requested rate through `devfreq_recommended_opp()` and applies it with `dev_pm_opp_set_rate()`.
- `imx_bus_get_cur_freq()` returns the current clock rate.
- If the node advertises `#interconnect-cells`, `imx_bus_init_icc()` optionally instantiates the SoC-specific interconnect provider named by the OF match data.
- Exit removes the OPP table and unregisters any ICC child.

## Dependencies
- Devfreq core, PM OPP, clock framework, DT matching, platform device registration, optional interconnect subsystem support.

## Integration points
- Uses OF compatibles like `"fsl,imx8mq-noc"` to select an ICC provider child name.
- Intended for manual control through the userspace devfreq governor rather than autonomous load tracking.

## Risks
- Because it defaults to userspace control, it provides no automatic policy and depends on an external actor to change frequency.
- If interconnect support is disabled, the driver only warns and continues, so bandwidth-provider functionality may be silently absent even though devfreq still works.

## Test/build signals
- Successful probe requires a valid clock and OPP table.
- Health signals include a devfreq device with `userspace` governor and optional successful ICC child registration for supported compatibles.
