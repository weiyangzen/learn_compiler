# Research: sources/linux/drivers/clk/imx/clk-imx8mp.c

## Purpose
Registers the main i.MX8MP clock tree, covering Anatop PLL programming, CCM core/bus/peripheral composites, CCGR distribution gates, CPU clock construction, and SoC-specific clock-rate constraints derived from operating mode.

## Important APIs/Data Structures
- Global `hws`/`clk_hw_data` indexed by `IMX8MP_CLK_*`: one published table for all exposed clocks.
- Parent tables `imx8mp_*_sels`: large declarative source inventories for CPU, GPU, NPU/ML, media, HDMI, storage, audio, networking, and peripheral clocks.
- Shared gate counters `share_count_nand`, `share_count_media`, `share_count_usb`, and `share_count_audio`: ensure groups of logical clocks sharing a CCGR bit are reference-counted together.
- `struct imx8mp_clock_constraints { unsigned int clkid; u32 maxrate; }` plus the common/nominal/overdrive constraint tables: this is the distinguishing policy layer in the file.
- Clock helpers from `"clk.h"` such as `imx_clk_hw_pll14xx`, `imx8m_clk_hw_composite*`, `imx8m_clk_hw_fw_managed_composite*`, `imx_clk_hw_gate2_shared2`, `imx_clk_hw_gate4`, and `imx_clk_hw_cpu`.

## Control Flow
- `imx8mp_clocks_probe()` maps the Anatop and CCM register spaces, allocates the onecell clock table, and imports external oscillator/ext-clock inputs.
- It registers PLL reference muxes, PLL blocks, bypass muxes, PLL output gates, SYS PLL fixed-factor derivatives, and clock-output pins from the Anatop region first.
- It then registers CCM core composites for A53, M7, ML/NPU, GPU, audio AXI, HSIO, and media ISP; bus composites for main/media/HDMI/NOC/ML/USB/audio/fabric domains; DRAM clocks; and a long series of peripheral composites.
- Next it registers the CCGR-distributed root clocks, including many shared-gate groups for NAND, media, USB, and audio.
- After validating the clock table, the driver applies always-on maximum-rate constraints from `imx8mp_clock_common_constraints`, then optionally applies additional `nominal` or `overdrive` limits based on the DT `fsl,operating-mode` property.
- Finally it publishes the OF provider and registers UART aliases.

## Dependencies
- Uses `dt-bindings/clock/imx8mp-clock.h` and `linux/units.h` for the constraint tables.
- Requires an Anatop node compatible with `"fsl,imx8mp-anatop"` plus the platform CCM MMIO resource.
- Depends on i.MX8M clock helper implementations and the generic clock framework.

## Integration Points
- Publishes the clock provider for compatible `"fsl,imx8mp-ccm"`.
- Couples DT policy into runtime behavior through the `fsl,operating-mode` property, which chooses whether nominal or overdrive rate ceilings are applied.
- Coordinates with firmware-managed DRAM handling through the dedicated `fw_managed` DRAM helpers.
- Serves downstream consumers across media, HDMI, NPU, VPU, audio, USB, storage, networking, and serial subsystems.

## Risks
- This is one of the densest clock-topology files in the set: it combines register programming, topology description, and policy constraints, so regressions can come from either structural or rate-limit edits.
- Constraint tables are partially annotated as fixing probable datasheet typos; changing them requires care because the code intentionally diverges from some published numbers.
- Shared-gate groups for media, USB, audio, and NAND are easy to break if logical clocks are moved between groups or new roots are added without sharing the correct counter.
- The driver suppresses bind attributes because safe unbind/rebind is not supported, which underscores teardown fragility.

## Test/Build Signals
- Probe-time mapping failures, provider-registration failures, and incomplete table population are the main local error signals; `imx_check_clk_hws()` runs before constraints and provider publication.
- Constraint application is an observable behavior signal: consumers should see `clk_set_rate` clamped to the configured common plus operating-mode-specific ceilings.
- Functional validation includes successful CPU clock creation, stable firmware-managed DRAM clocks, correct media/USB/audio shared-gate behavior, and UART clock alias availability after boot.
