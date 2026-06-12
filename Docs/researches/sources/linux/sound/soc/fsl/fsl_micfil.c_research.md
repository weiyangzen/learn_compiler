# Research: sources/linux/sound/soc/fsl/fsl_micfil.c

## Purpose

`fsl_micfil.c` implements the NXP MICFIL PDM microphone ALSA SoC capture driver. It configures MICFIL clocks, decimation quality, DMA capture, per-channel gain/range and DC-remover controls, hardware voice activity detection, IRQ handling, regmap state, and runtime PM across i.MX MICFIL variants.

## Important APIs/Data Structures

- `struct fsl_micfil` stores platform/regmap/SoC pointers, bus and application clocks, PLL clock sources, DMA and SDMA configuration, rate constraints, dataline mask, IRQs, quality, DC remover state, HWVAD state, version/parameter registers, and clock/decimation flags.
- `struct fsl_micfil_soc_data` describes FIFO count/depth, valid datalines, DMA type, VERID support, volume-control mode, supported formats, FIFO offset, default quality, and range calculation constants.
- Control helpers implement quality selection, per-channel range or signed volume controls, DC remover state, HWVAD enable/init-mode controls, HWVAD HPF/ZCD/gain controls, and volatile `VAD Detected`.
- DAI ops include startup rate constraints, trigger, `hw_params`, `hw_free`, and DAI probe.
- IRQ paths include normal MICFIL data IRQ, MICFIL error IRQ, HWVAD event threaded IRQ, and HWVAD error IRQ.
- Regmap callbacks define readable, writable, and volatile register sets, with an alternate layout for i.MX943 FIFO offset handling.

## Control Flow

Probe allocates private state, resolves SoC data, gets the application and bus clocks, discovers PLL parents and constrains rates, maps registers, initializes the appropriate regmap, validates `fsl,dataline`, requests four IRQ lines, fills RX DMA address and burst defaults, enables runtime PM, reads optional VERID/PARAM fields, switches regmap cache-only, registers the DMAengine PCM platform, sets capture formats from SoC data, and registers the ASoC component/DAI.

DAI probe initializes default quality, card pointer, output gain/range defaults, DC remover bypass for all channels, RX DMA data, and FIFO watermark. `hw_params` disables the module, enables the requested channel count, reparents the root clock to the 8 kHz or 11.025 kHz PLL family, sets `mclk`, programs decimation bypass for DSD or CIC OSR/CLKDIV for PCM, applies quality, configures HWVAD channel/OSR, and updates SDMA/eDMA burst configuration. Trigger start resets hardware, enables DMA request mode and error interrupts, enables PDM capture, and optionally starts HWVAD; trigger stop disables HWVAD and the module.

Runtime suspend caches regmap, disables the application clock if active and the bus clock. Runtime resume enables clocks, exits cache-only mode, marks regmap dirty, and syncs cached configuration.

## Dependencies

The driver depends on ALSA SoC controls/DAI, DMAengine PCM, regmap, clocks, runtime PM, IRQs, OF resources, `linux/dma/imx-dma.h` SDMA peripheral configuration, and `fsl_utils.h` PLL/rate helper functions. It includes `fsl_micfil.h` for all register and version/parameter definitions.

## Integration Points

- Device tree compatibles include `fsl,imx8mm-micfil`, `fsl,imx8mp-micfil`, `fsl,imx93-micfil`, and `fsl,imx943-micfil`.
- Clocks are named `ipg_clk_app`, `ipg_clk`, optional `clkext3`, and PLLs discovered through Freescale ASoC utilities.
- `fsl,dataline` chooses valid PDM data lines within the SoC mask.
- The DAI exports capture only, up to eight channels, with SoC-specific S16/S32/DSD format masks.
- The VAD interrupt path notifies the ALSA control named `VAD Detected`.

## Risks

Clock rate math and PLL reparenting must match sample rate families or capture clocks drift. DSD capture bypasses decimation and disables HWVAD use. Range limits depend on quality and SoC constants, so unsupported range settings can produce unreliable samples. IRQ status registers are write-one-to-clear and must not be cached incorrectly. Runtime PM must not disable `mclk` twice; `mclk_flag` tracks ownership. This snapshot includes duplicated statements and a stray comment terminator in the probe/reset/control areas, making compile checks especially important for this source copy.

## Test/Build Signals

Build signals include MICFIL driver compilation with `fsl_utils`, regmap, DMAengine PCM, and i.MX DMA headers. Runtime signals include valid rate constraints from available PLLs, successful four-IRQ registration, accepted dataline masks, clean regmap sync after suspend/resume, no FIFO over/underflow messages during capture, correct channel count and DMA burst behavior, and HWVAD control notifications when voice activity is detected.
