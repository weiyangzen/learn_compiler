# Research: sources/linux/sound/soc/fsl/fsl_sai.h

## Purpose

This header defines the SAI driver contract shared by `fsl_sai.c`: register offsets, bit fields, supported PCM/DSD formats, clock IDs, dataline constants, SoC capability structures, hardware version/parameter structures, and the main `struct fsl_sai` runtime state.

## Important APIs/Data Structures

- Register macros map the SAI TX/RX register layout, including version/parameter registers, control/configuration registers, data/FIFO registers, masks, timestamp counters, and optional MCLK divider registers.
- Direction helpers such as `FSL_SAI_xCSR(tx, ofs)`, `FSL_SAI_xCRn(tx, ofs)`, `FSL_SAI_xDR0(tx)`, `FSL_SAI_xFR0(tx)`, and `FSL_SAI_xMR(tx)` abstract TX/RX register selection.
- Bit masks define CSR enable/status/interrupt bits, CR2 clock source/divider bits, CR3 dataline enable bits, CR4 frame/format/FIFO-combine bits, CR5 word width/first-bit fields, MCTL/MDIV fields, and timestamp controls.
- `struct fsl_sai_soc_data` captures SoC-level behavior used during probe and stream setup.
- `struct fsl_sai_verid` and `struct fsl_sai_param` hold decoded hardware version and capability register values.
- `struct fsl_sai_dl_cfg` describes one dataline routing mode, with type, pin count, mask, first FIFO offset, and FIFO stride per direction.
- `struct fsl_sai` stores all mutable driver state for clocks, regmap, DMA, datalines, runtime mode flags, constraints, pinctrl, PM QoS, and DAI templates.

## Control Flow

The header does not execute code, but its macros determine almost every register operation in `fsl_sai.c`. Probe uses `struct fsl_sai_soc_data` to choose register offsets and maximum register range. `hw_params` uses dataline and CRn macros to program FIFO layout and frame format. Trigger and PM paths use CSR macros for enable/reset/interrupt sequencing. Timestamp controls use the TTCTL/RTCTL and counter register definitions.

## Dependencies

The header depends on `linux/dma/imx-dma.h` for SDMA peripheral configuration and `sound/dmaengine_pcm.h` for DMA parameter structures. It expects Linux bit helpers such as `BIT()` and `GENMASK()` from included kernel headers through the C file include chain.

## Integration Points

The constants are consumed by the SAI platform driver and by ALSA control definitions in `fsl_sai.c`. `FSL_SAI_FORMATS` defines the PCM formats advertised to ASoC. The clock ID constants are the public values accepted by `set_sysclk`. Dataline constants define the DT `fsl,dataline` encoding interpreted by the C driver.

## Risks

Register offsets vary by SoC through `reg_offset`, so misuse of direct TX/RX register constants where an offset macro is required can hit the wrong register window. The header includes a likely typo in `FAL_SAI_NUM_RATES` naming, but the C file uses that same spelling consistently. Bitfield macros assume valid arguments; for example frame/word width helpers subtract one and do not guard zero. Dataline masks are limited to eight lines by `FSL_SAI_DL_NUM`.

## Test/Build Signals

Build failures will surface if kernel APIs change around `struct sdma_peripheral_config`, dmaengine PCM types, or bit helper availability. Runtime signals tied to this header are indirect: wrong masks or offsets would appear as broken stream start, clocking failures, FIFO underrun/overrun IRQs, timestamp control misbehavior, or missing support for newer hardware registers.
