# Research: sources/linux/drivers/clk/mvebu/ap806-system-controller.c

## Purpose
- Exposes AP806/AP807 system-controller-derived clocks, deriving CPU cluster PLLs and fixed peripheral clocks from Sample-at-Reset values.

## Important APIs/Data Structures
- `ap806_get_sar_clocks()` and `ap807_get_sar_clocks()` translate SAR frequency-mode encodings into CPU and DDR clock rates.
- `ap806_clk_data` is a six-clock onecell provider containing two cluster PLLs, a fixed 1.2 GHz clock, and three derived clocks.

## Control Flow
- `ap806_syscon_common_probe()` reads the SAR register through syscon/regmap, dispatches to the AP806 or AP807 mode decoder based on DT compatibility, registers six fixed/fixed-factor clocks, and installs an OF clock provider.
- There are two probe wrappers: one for a legacy binding using the node itself as syscon, and one for the newer split binding using the parent syscon node.

## Dependencies
- Uses syscon/regmap, common clock fixed-rate/fixed-factor registration, and the AP/CP unique-name helper.

## Integration Points
- Provides parent cluster clocks for `ap-cpu-clk.c`.
- Supports both legacy `marvell,ap806-system-controller` and newer `marvell,ap806-clock` / `marvell,ap807-clock` bindings.

## Risks
- Supported SAR mode tables are sparse and hardcoded; unknown firmware modes fail probe with `-EINVAL`.
- The cleanup path uses `clk_unregister_fixed_factor()` for `ap-dclk`, which is actually registered as fixed-rate, suggesting a minor API mismatch risk in failure handling.

## Test/Build Signals
- Build signal: two builtin platform drivers cover legacy and modern bindings.
- Runtime signal: probe reports invalid SAR values and regmap read failures directly.
