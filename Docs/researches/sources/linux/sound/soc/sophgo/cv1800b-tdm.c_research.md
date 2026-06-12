# Research: sources/linux/sound/soc/sophgo/cv1800b-tdm.c

## Purpose
This file implements the Sophgo CV1800B I2S/TDM CPU DAI driver with DMAengine PCM support for playback and capture.

## Important APIs/Data Structures
`struct cv1800b_i2s` stores MMIO base, clocks, device, DMA metadata, MCLK rate, and optional fixed BCLK ratio. Register masks cover block mode, frame/slot settings, data format, FIFO/reset controls, clock dividers, and enable bits. The DAI template is `cv1800b-i2s` with playback/capture up to two channels and 8 kHz to 192 kHz.

## Control Flow
Probe maps registers, captures physical FIFO addresses for DMA, enables `i2s` and `mclk` clocks, initializes TDM/DMA mode, registers the ASoC component/DAI, and registers generic DMAengine PCM. `set_fmt` accepts I2S in master or slave mode. `set_sysclk` programs MCLK and output enable. `hw_params` programs slot/frame fields, derives MCLK if missing, computes BCLK divider from rate and channel width or fixed ratio, sets word length, selects TX/RX mode, and resets FIFOs/I2S. Trigger toggles the I2S enable bit. Remove disables hardware.

## Dependencies
It depends on OF platform probing, clocks, MMIO, DMAengine PCM, ASoC DAI ops, bitfield helpers, overflow checks, and simple-card style machine wiring.

## Integration Points
OF compatible is `sophgo,cv1800b-i2s`. The driver supplies DMA data for both playback and capture and can connect to the internal ADC/DAC codecs.

## Risks
Only I2S format is supported despite TDM naming. Clock rates must align with BCLK requirements. The inspected source includes a duplicate local `u32 val;` declaration in slot setup, which is a build failure until corrected.

## Test/Build Signals
Build with `CONFIG_SND_SOC_CV1800B_TDM`. Runtime tests should cover master/slave modes, 16/24-bit formats, MCLK provided and derived modes, playback/capture trigger ordering, and remove-time hardware disable.
