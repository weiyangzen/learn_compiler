# Research: sources/linux/drivers/bus/imx-aipstz.c

## Purpose
Initializes the i.MX AIPSTZ security bridge with a default access-control register set and repopulates child devices behind that bus.

## Important APIs/data structures
- `struct imx_aipstz_config`: register image for `MPR0` and `OPACR0..4`.
- `struct imx_aipstz_data`: driver state with the mapped register base and selected default config.
- `imx_aipstz_apply_default()`: writes the default access-control values.
- `imx_aipstz_probe()`, `imx_aipstz_remove()`, `imx_aipstz_runtime_resume()`: lifecycle entry points.
- `imx8mp_aipstz_default_cfg`: current built-in configuration for `fsl,imx8mp-aipstz`.

## Control flow
- Probe allocates state, maps the AIPSTZ registers, fetches the SoC-specific config from the OF match table, writes the defaults, enables runtime PM, and populates children with `of_platform_populate()`.
- Remove simply depopulates child devices.
- Runtime resume rewrites the default register values because power-domain off can lose the security configuration.

## Dependencies
- Platform driver core and OF match/populate helpers.
- Runtime PM helpers.
- Direct MMIO accessors for register programming.

## Integration points
- Acts as a bus/bridge driver that configures security policy before child devices behind the bridge are instantiated.
- The OF match table links SoC compatibility strings to register defaults.

## Risks
- The current default config only explicitly initializes `mpr0`; zero-initialized `opacr*` values are implicit and may be easy to misread.
- Runtime restore assumes the same static configuration is always correct after resume.
- Child probing depends on the bridge being configured first; probe ordering matters.

## Test/build signals
- Build-time signal is standard `module_platform_driver()` registration.
- Runtime validation is minimal: successful child population after probe and no PM-resume regressions when the power domain cycles.
- There are no selftests or debug interfaces in the file.
