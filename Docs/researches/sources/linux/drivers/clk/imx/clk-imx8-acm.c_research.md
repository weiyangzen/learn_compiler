# Research: sources/linux/drivers/clk/imx/clk-imx8-acm.c

## Purpose
Implements the Audio Clock Mux driver for i.MX8 QM/QXP/DXL SoCs. Unlike the large CCM drivers, this file focuses on registering mux-only audio routing clocks inside the ACM block and preserving their register state across runtime PM.

## Important APIs/Data Structures
- `struct clk_imx8_acm_sel`: per-clock mux descriptor carrying name, clock ID, parent table, register offset, and bitfield geometry.
- `struct imx8_acm_soc_data`: SoC-specific bundle of selection tables and the mutable `mclk_sels` array used to splice registered muxes back into later parent lists.
- `struct imx8_acm_priv`: runtime state containing mapped registers, PM-domain bookkeeping, SoC data, and saved register values.
- SoC tables `imx8qm_sels`, `imx8qxp_sels`, and `imx8dxl_sels`: declarative mux inventories for each supported ACM variant.
- `struct clk_imx_acm_pm_domains`: tracks multiple attached power domains and their device links.

## Control Flow
- `imx8_acm_clk_probe()` maps the ACM register block, allocates private state plus a onecell clock table, attaches to all declared power domains, and enables runtime PM before clock registration.
- It iterates over the SoC-specific `sels[]` array and registers each mux with `devm_clk_hw_register_mux_parent_data_table()`.
- During that loop, when `AUD_CLK0_SEL` and `AUD_CLK1_SEL` are registered, the file writes their `clk_hw` pointers back into the `mclk_sels` parent-data arrays so later muxes can reference those newly created clocks as parents.
- After all muxes exist, the driver publishes the OF clock provider and drops its runtime PM reference.
- Runtime suspend/resume are shallow state-save operations: read every mux register into `priv->regs[]` on suspend, then write them back on resume.
- `remove()` disables runtime PM and detaches any extra power domains.

## Dependencies
- Uses clock IDs from `dt-bindings/clock/imx8-clock.h`.
- Matches three compatible strings: `"fsl,imx8qm-acm"`, `"fsl,imx8qxp-acm"`, and `"fsl,imx8dxl-acm"`.
- Depends on generic power-domain helpers, runtime PM, and the common clock framework.

## Integration Points
- Exposes the ACM block as a platform driver and OF clock provider for downstream audio clients.
- Integrates with genpd by attaching every listed `power-domains` phandle and creating runtime-PM-aware device links.
- Uses parent clocks named through `fw_name` entries, so the ACM block is tightly coupled to other audio clock producers in the DT clock namespace.

## Risks
- The mutable `mclk_sels` arrays are patched after registration begins; if registration order changes, later muxes can end up with incomplete parent metadata.
- Register save/restore assumes one saved slot per selector entry and that re-writing raw mux values is always safe after resume.
- Power-domain attachment is only special-cased when more than one domain exists, so mismatched DT domain topology could change probe behavior.
- Most muxes are registered with `CLK_SET_RATE_NO_REPARENT`, which protects topology but can surprise consumers expecting parent migration during rate changes.

## Test/Build Signals
- Probe failure paths are explicit around MMIO mapping, memory allocation, PM-domain attachment, mux registration, and provider registration.
- Runtime PM is a key behavioral signal: successful suspend/resume should preserve ACM routing without audio path drift.
- `imx_check_clk_hws()` is called only on an error path here, so successful registration relies more heavily on correct `sels[]` tables and consumer-visible mux availability.
