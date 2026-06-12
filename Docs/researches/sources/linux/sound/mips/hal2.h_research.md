# Research: sources/linux/sound/mips/hal2.h

## Purpose
This header defines register bit masks, indirect register addresses, and memory-mapped register layouts for the SGI HAL2 sound processor. It is the hardware contract consumed by `hal2.c`.

## Important APIs and Data Structures
The file defines status/revision bits such as `H2_ISR_TSTATUS`, `H2_ISR_GLOBAL_RESET_N`, `H2_ISR_CODEC_RESET_N`, and `H2_REV_*`. It defines indirect address register masks, DMA port enable bits, DMA endian bits, DAC/ADC control registers, CODEC control bit positions, Bresenham clock generator registers, and Unix timer registers.

Register-layout structures are `struct hal2_ctl_regs`, `struct hal2_aes_regs`, `struct hal2_vol_regs`, and `struct hal2_syn_regs`. These model the HAL2 control, AES, volume, and synth register windows as `u32` memory-mapped fields with padding to match hardware offsets.

## Control Flow
The header has no executable control flow. Its constants drive `hal2.c` indirect read/write sequencing, chip reset/detection, DMA port setup, clock programming, and mixer gain/attenuation programming.

## Dependencies
It includes `<linux/types.h>` for fixed-size integer types. All other dependencies are consumers that know how to map HAL2 register windows and perform raw reads/writes.

## Integration Points
`hal2.c` includes this header to address `ctl_regs`, read `rev`, operate the indirect address/data registers, set DMA port bits, program DAC/ADC registers, and configure Bresenham clocks. The structure layouts must match the SGI HAL2 hardware map used through HPC3 PBUS external register windows.

## Risks
Any incorrect offset, mask, or shift can cause writes to the wrong hardware field, breaking DMA, clocking, mute/gain, or reset behavior. The register structs rely on exact padding arrays rather than generated offsets, so changes should be made with hardware documentation in hand. The header exposes only definitions, so misuse in consumers is the main hazard.

## Test and Build Signals
Build signals are successful compilation of `hal2.c` and no undefined HAL2 macros. Runtime signals include successful HAL2 revision detection, correct DAC/ADC DMA enabling, accurate mixer attenuation/gain behavior, and valid sample-rate programming. Bad constants often surface as stuck indirect transactions, no audio, wrong channel format, or failed audio-present detection.
