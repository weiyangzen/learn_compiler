# Research: sources/linux/sound/soc/tegra/tegra20_das.c

## Purpose
This file implements the Tegra20 DAS, a digital audio switch that routes Tegra digital audio ports to digital audio controllers. It initializes a basic DAP-to-DAC and DAC-to-DAP routing configuration through MMIO regmap writes.

## Important APIs and Data Structures
`struct tegra20_das` holds the regmap. Register definitions describe the DAP control-select table and DAC input data/clock select table, including counts, strides, field positions, and encoded DAP/DAC IDs.

Helpers `tegra20_das_connect_dap_to_dac()` and `tegra20_das_connect_dac_to_dap()` program the two routing directions. `tegra20_das_wr_rd_reg()` validates regmap accesses across the strided register windows.

## Control Flow
Probe allocates state, maps the MMIO resource, initializes a flat cached regmap, then programs default routes: DAP1 to DAC1 with DAC1 input from DAP1, and DAP3 to DAC3 with DAC3 input from DAP3. The file comments explicitly state that the driver does not validate routing correctness beyond these writes.

## Dependencies
The driver depends on platform devices, MMIO resource mapping, regmap, ASoC headers for audio context, and OF matching.

## Integration Points
It matches `nvidia,tegra20-das` and registers platform driver `tegra20-das`. It provides board-level digital routing needed by Tegra20 audio controllers such as I2S and AC97, although it exposes no dynamic ALSA controls.

## Risks
The routing is hard-coded at probe and intentionally dumb; invalid or board-specific topologies require code changes rather than runtime configuration. No locking or validation is needed today because only probe writes routes, but that also means later route changes are unsupported. Register window boundaries rely on count/stride constants.

## Test and Build Signals
Build signals are successful compilation with regmap MMIO support. Runtime signals include successful probe on `nvidia,tegra20-das`, expected MMIO writes to DAP1/DAC1 and DAP3/DAC3 route registers, and downstream Tegra20 audio paths working with the default routing.
