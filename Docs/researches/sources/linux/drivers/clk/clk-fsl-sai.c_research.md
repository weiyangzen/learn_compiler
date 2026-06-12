# Research: sources/linux/drivers/clk/clk-fsl-sai.c

## Purpose
Exposes Freescale/NXP SAI-generated bit clocks, and optionally master clocks, as generic CCF clocks by composing hardware gate and divider blocks around the SAI register file.

## Important APIs/data structures
- `struct fsl_sai_data` captures per-SoC register offset and whether MCLK is available.
- `struct fsl_sai_clk` stores divider/gate primitives, exported `clk_hw` pointers, and a shared spinlock.
- `fsl_sai_clk_register()` assembles one composite clock from a divider and gate pair.
- `fsl_sai_of_clk_get()` maps DT clock specifiers to BCLK or optional MCLK.

## Control flow
- `fsl_sai_clk_probe()` allocates state, maps the SAI register space, enables the optional bus clock, initializes the shared lock, then registers BCLK and conditionally MCLK composites.
- Registration programs the direction bit, sets up divider and gate register locations, builds a composite clock with `CLK_SET_RATE_GATE`, and stores the returned `clk_hw`.
- The OF provider can return BCLK by default or MCLK when the caller supplies argument `1` on compatible hardware.

## Dependencies
- Generic composite, divider, and gate clock helpers.
- MMIO access to the SAI block.
- Optional bus clock named `"bus"`.
- DT match data for VF610 and i.MX8MQ variants.

## Integration points
- Matches `fsl,vf610-sai-clock` and `fsl,imx8mq-sai-clock`.
- Publishes one or two clocks to DT consumers such as audio subsystems needing externally visible SAI-derived clocks.

## Risks
- The driver writes clock-direction control directly during registration, so probe ordering relative to other SAI configuration code matters.
- Parent selection is fixed to parent index 0; if board wiring or future hardware needs more sources, the model would need extension.
- MCLK exposure depends entirely on match data and phandle arguments, so consumer DT must match the selected SoC variant exactly.

## Test/build signals
- No dedicated tests are present.
- Build/runtime signals are successful composite registration, bus-clock enablement, and OF provider export.
