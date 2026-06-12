# Research: sources/linux/include/linux/dma/qcom_bam_dma.h

## Purpose
This header defines command element helpers for Qualcomm BAM DMA command streams.

## Important APIs/Data Structures
`struct bam_cmd_element` stores command address, command data, and command type. `enum bam_command_type` identifies write, read, command, and no-op style elements. Inline helpers populate command elements for register writes and no-op padding.

## Control Flow
Drivers build arrays of `bam_cmd_element` entries, use helper functions to encode command type and payload, and submit them through BAM DMA transfer paths.

## Dependencies
It depends on DMA address/register command conventions used by the Qualcomm BAM DMA controller.

## Integration Points
The header bridges BAM-aware peripheral drivers with command descriptor formatting expected by the BAM DMA engine.

## Risks
Command address and data fields are hardware-visible. Wrong command type or malformed padding can make the controller write incorrect registers or stall a pipe.

## Test/Build Signals
Signals include BAM DMA client builds, command descriptor encoding tests, register-write command execution, no-op handling, and error recovery for malformed command lists.
