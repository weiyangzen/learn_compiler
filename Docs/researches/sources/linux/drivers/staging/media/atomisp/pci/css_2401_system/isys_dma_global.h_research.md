# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/isys_dma_global.h

## Purpose
Defines global ISP2401 input-system DMA configuration types and constants.

## Important APIs/Data Structures
Defines IBUF-to-DDR/VMEM connections, zero/sign extension values, `isys2401_dma_port_cfg_t`, `isys2401_dma_connection`, `isys2401_dma_extension`, and `isys2401_dma_cfg_t`. Declares per-DMA channel limits.

## Control Flow
No executable flow. Types describe DMA channel/port programming inputs.

## Dependencies
Depends on `type_support.h` and DMA id/channel types from system headers.

## Integration Points
Used by ISYS DMA setup and private register helpers.

## Risks
The file duplicates CSS DMA concepts locally; divergence from shared DMA definitions can create inconsistent programming.

## Test/Build Signals
Build validates enum compatibility. Runtime signal is successful IBUF-to-memory DMA transfers.
