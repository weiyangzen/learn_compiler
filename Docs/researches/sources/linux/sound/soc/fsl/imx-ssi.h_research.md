# Research: sources/linux/sound/soc/fsl/imx-ssi.h

## Purpose
`imx-ssi.h` defines the register map, bit masks, divider IDs, and private state for the i.MX SSI ASoC DAI driver. It is the shared low-level contract for SSI setup, DMA configuration, AC97 support, and optional FIQ PCM operation.

## Important APIs/Data Structures
- Register offsets cover TX/RX FIFOs, SCR, SISR, SIER, STCR/SRCR, clock-control registers, FIFO status/control, test, option, AC97, and masks.
- Bit macros encode SSI enable, I2S mode, sync/network mode, FIFO enables, clock polarity/direction, word length, divider fields, FIFO watermarks, and AC97 controls.
- Divider IDs include `IMX_SSI_TX_DIV_*` and `IMX_SSI_RX_DIV_*`.
- `struct imx_ssi` stores AC97 device/DAI, clock, MMIO base, IRQ/FIQ state, DMA parameters/filter data, and FIQ params.

## Control Flow
The header does not execute code. The SSI implementation uses these constants to program registers and uses `struct imx_ssi` as its per-device driver data across probe, DAI operations, DMA/FIQ backend initialization, and AC97 handling.

## Dependencies
- Includes DMAengine, i.MX DMA, ASoC DMAengine PCM, and `imx-pcm.h`.
- Register definitions depend on the i.MX SSI hardware layout.

## Integration Points
- Used by `imx-pcm-fiq.c` for FIQ buffer/base setup and by the SSI DAI driver for PCM backend selection.
- Bridges SSI register programming with DMAengine parameters and optional AC97 callbacks.

## Risks
- Hardware bit definitions are untyped macros, so invalid values can be composed without compile-time checking.
- The struct mixes AC97, DMA, FIQ, and core SSI state, increasing coupling between features.
- Duplicate `SSI_FIFO_ENABLE_0_SHIFT` definitions for TX/RX contexts require careful interpretation.

## Test/Build Signals
- Build signal is successful SSI/PCM backend compilation.
- Runtime signals include correct SSI clocking, FIFO watermarks, DMA/FIQ operation, and AC97 mode if enabled.
- Register-level tests are hardware playback/capture tests across I2S, network/TDM, and AC97 modes.
