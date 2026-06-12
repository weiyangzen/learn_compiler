# Research: sources/linux/drivers/clk/imx/clk-imx8mp-audiomix.c

## Purpose
Implements the i.MX8MP Audio Block Controller clock provider. The driver registers the internal audiomix gates and muxes plus the dedicated SAI PLL, then preserves the block's register state across runtime PM.

## Important APIs/Data Structures
- `struct clk_imx8mp_audiomix_sel`: descriptor for each audiomix clock element, carrying either a single gate parent or a mux parent table plus register/bitfield metadata.
- Macro-generated descriptor sets `CLK_GATE`, `CLK_SAIn`, `CLK_PDM`, and `CLK_GATE_PARENT`: compress the repetitive registration of SAI IPG/MCLK clocks and simple gates.
- `static struct clk_imx8mp_audiomix_sel sels[]`: master inventory of the block's exported clocks.
- `static const u16 audiomix_regs[]`: whitelist of block registers that must be saved and restored across suspend/resume.
- `struct clk_imx8mp_audiomix_priv`: combines the MMIO base, saved register image, and an embedded onecell clock table.

## Control Flow
- `clk_imx8mp_audiomix_probe()` allocates a private object large enough to hold `IMX8MP_CLK_AUDIOMIX_END` clock pointers, maps the MMIO region, and enables runtime PM before registering clocks.
- It walks `sels[]`, registering either a gate or mux depending on `num_parents`, and stores each `clk_hw` in the embedded onecell table.
- After the table-driven clocks are in place, the probe registers the dedicated SAI PLL chain explicitly: ref-select mux, PLL itself, bypass mux, gated output, and a fixed-factor `/2` derivative.
- The driver publishes the OF clock provider, optionally creates an auxiliary reset-controller device if `#reset-cells` is present, then drops the runtime PM reference.
- Runtime suspend/resume delegate to `clk_imx8mp_audiomix_save_restore()`, which snapshots or restores every register listed in `audiomix_regs[]`.

## Dependencies
- Uses clock IDs from `dt-bindings/clock/imx8mp-clock.h`.
- Matches the `"fsl,imx8mp-audio-blk-ctrl"` compatible string.
- Depends on runtime PM, the auxiliary bus for optional reset support, and common clock framework helpers including `imx_dev_clk_hw_pll14xx`.

## Integration Points
- Exposes a dedicated OF clock provider for the audio block, separate from the main i.MX8MP CCM driver.
- Consumes parent clocks by DT clock names such as `ahb`, `axi`, `sai*_mclk`, `spdif_extclk`, and `osc_24m`.
- Optionally integrates with reset-controller infrastructure by instantiating an auxiliary `"reset"` device when reset cells are described in DT.

## Risks
- The driver uses a mixed table-driven and hand-registered approach; the audiomix PLL path is outside `sels[]`, so edits must keep IDs and ordering coherent across both sections.
- Suspend/resume correctness depends on `audiomix_regs[]` being complete and in sync with the registers actually programmed by the registered clocks.
- Runtime PM is enabled before registration so clocks can be used safely during setup; changing that ordering risks inaccessible registers or broken clock usage accounting.
- The optional reset-controller creation returns `-ENODEV` if auxiliary-device creation fails, which can make reset support issues look like probe failures for the whole block.

## Test/Build Signals
- Probe error handling is explicit around each registration stage and around OF provider publication.
- Runtime PM correctness is a key signal: mux and gate selections should survive suspend/resume because the driver saves and restores the block registers.
- Functional validation includes presence of the audiomix clock provider, availability of SAI MCLK selectors/gates, and successful registration of the dedicated `sai_pll` clock chain.
