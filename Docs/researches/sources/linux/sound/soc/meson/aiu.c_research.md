# Research: sources/linux/sound/soc/meson/aiu.c

## Purpose
This file is the core Meson AIU platform driver. It resets and maps the AIU, initializes the shared regmap and clocks, registers the AIU CPU component with FIFO and encoder DAIs, and registers HDMI/internal-DAC codec-control components.

## Important APIs and Data Structures
`struct aiu_platform_data` describes SoC capabilities such as internal ACODEC presence and extended I2S divider support. `struct aiu` stores SPDIF MCLK, I2S/SPDIF interface clocks and IRQs, and the platform data.

Important functions include `aiu_probe()`, `aiu_remove()`, `aiu_of_xlate_dai_name()`, `aiu_clk_get()`, `aiu_clk_bulk_get()`, and the CPU component probe/remove callbacks. `aiu_cpu_dai_drv[]` defines `I2S FIFO`, `SPDIF FIFO`, `I2S Encoder`, and `SPDIF Encoder`.

## Control Flow
Probe allocates `struct aiu`, reads match data, resets the device, maps MMIO, creates a 32-bit regmap, gets named I2S and SPDIF IRQs, obtains the global and per-interface clocks, registers the CPU component/DAIs, registers the HDMI codec-control component, and conditionally registers the internal ACODEC control component. On codec-control registration failure it unregisters the ASoC component.

The CPU component probe enables the I2S pclk because the SPDIF source DAPM control needs register access. The OF DAI-name translator expects two args: component id and DAI index; it verifies the component id and maps the index to the registered DAI name.

## Dependencies
The file depends on platform/OF APIs, reset, regmap MMIO, clocks, ASoC component/DAI APIs, Meson AIU DT bindings, `aiu.h`, and `aiu-fifo.h`. It calls registration functions implemented in the AIU codec-control files.

## Integration Points
The platform driver matches `amlogic,aiu-gxbb`, `amlogic,aiu-gxl`, `amlogic,aiu-meson8`, and `amlogic,aiu-meson8b`. `gx-card`-style machine drivers reference the CPU and codec-control DAIs by OF phandles. DAPM routes connect FIFO DAIs to encoder DAIs and choose the SPDIF encoder source.

## Risks
All AIU subcomponents share one device and regmap, so component unregister on partial failure must keep ordering correct. DAI-name translation depends on stable DT binding ids and DAI array order. The CPU component keeps I2S pclk enabled for control access; power-management changes must preserve register availability for DAPM controls.

## Test and Build Signals
Build signals include the AIU composite module linking all FIFO, encoder, and codec-control ops. Runtime signals include successful probe with clocks `pclk`, `spdif_mclk`, I2S/SPDIF clock bundles, named IRQs, visible four CPU DAIs, HDMI control registration, optional ACODEC control registration on GXL data, and working DAPM SPDIF source selection.
