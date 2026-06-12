# Research: sources/linux/drivers/media/pci/cx25821/cx25821-sram.h

## Purpose
Defines the cx25821 on-chip SRAM layout for video, audio, and MBIF command blocks, instruction queues, cluster descriptor tables, and cluster buffers.

## Important APIs/data structures
- Size constants include `VID_CMDS_SIZE`, `AUDIO_CMDS_SIZE`, `VID_IQ_SIZE`, `AUDIO_IQ_SIZE`, `VID_CDT_SIZE`, `AUDIO_CDT_SIZE`, `VID_CLUSTER_SIZE`, and `AUDIO_CLUSTER_SIZE`.
- RX SRAM offsets cover video/audio/MBIF command blocks, IQs, CDTs, and upstream clusters.
- TX SRAM offsets cover downstream video/audio clusters.
- Conversion macros translate byte counts to dwords, qwords, and owords.

## Control flow
No runtime control flow. The layout constants are consumed by the SRAM channel descriptor table in `cx25821-core.c`.

## Dependencies
No external dependencies beyond the preprocessor. The values must match hardware SRAM partitioning and the register programming model.

## Integration points
`cx25821_sram_channels[]` maps these offsets to channel names and DMA registers. SRAM setup routines write command blocks, CDTs, and FIFO pointers using the offsets from this header.

## Risks
The map is dense and manually maintained. Any overlap or wrong size can corrupt adjacent channel state. The header comments note very small free SRAM regions, so changes require careful capacity accounting. Audio uses three clusters while video uses up to four, which setup code must preserve.

## Test/build signals
Compilation validates symbol availability. Runtime validation comes from stable DMA on all video channels and audio channel 8 without RISC errors or FIFO overruns.
