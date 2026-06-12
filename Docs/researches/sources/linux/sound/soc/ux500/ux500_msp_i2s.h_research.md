# Research: sources/linux/sound/soc/ux500/ux500_msp_i2s.h

## Purpose

`ux500_msp_i2s.h` defines the Ux500 MSP register map, bitfields, protocol enums, configuration structures, runtime state, and public low-level function prototypes for the MSP I2S/PCM controller.

## Important APIs/Data Structures

- Register offsets include `MSP_DR`, `MSP_GCR`, `MSP_TCF`, `MSP_RCF`, `MSP_SRG`, `MSP_DMACR`, interrupt registers, multichannel registers, and test registers.
- Bitfield macros encode global config, protocol descriptor, sample-rate generator, DMA, FIFO, and multichannel settings.
- Enums describe direction, data size, state, protocol, phase mode, frame length, element length, data delay, clock edge, byte transfer order, and companding.
- `struct msp_protdesc` models protocol timing and formatting.
- `struct ux500_msp_config` is the complete low-level setup request consumed by `ux500_msp_i2s_open()`.
- `struct ux500_msp` stores MMIO base, device, DMA bus address, state, busy directions, default element length, loopback, and computed bit clock.

## Control Flow

The header has no executable flow. The DAI implementation fills `struct ux500_msp_config`, and `ux500_msp_i2s.c` translates that into register writes. State transitions are represented by `enum msp_state` values idle, configured, and running, though the implementation primarily checks idle/configured and direction busy bits.

## Dependencies

It depends on Linux platform-device declarations and common bit macros included by consumers. ALSA trigger constants are not needed in the header but are used by the implementation.

## Integration Points

This header is the contract between the ASoC DAI layer and the MSP register layer. It also provides the DMA bus address field used by the Ux500 dmaengine PCM wrapper and DAI DMA metadata.

## Risks

Large numbers of numeric register encodings make off-by-shift or wrong-mask bugs hard to detect at compile time. Some names overlap concepts such as frame length versus frame period. The config structure allows combinations that hardware or implementation may reject only at runtime.

## Test/Build Signals

Build signals include consistent use of all struct fields by `ux500_msp_dai.c` and `ux500_msp_i2s.c`. Runtime signals include correct MMIO programming for I2S and PCM modes, valid DMA address setup using `MSP_DR`, and expected state/busy-direction transitions across open, trigger, and close.
