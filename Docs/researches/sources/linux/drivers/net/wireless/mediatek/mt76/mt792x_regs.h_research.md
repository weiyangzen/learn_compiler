# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_regs.h

## Purpose
This header defines the shared MT792x register map and bitfields used by MAC, DMA, PM, firmware ownership, USB, and debug paths.

## Important APIs/Data Structures
Important groups include PLE/PSE queue registers, TMAC/AGG/ARB/RMAC/MIB per-band register macros, WFDMA0 global/interrupt/ring registers, MCU command bits, firmware power/status registers, PCIe MAC/PM registers, DMASHDL controls, USB UDMA/UWFDMA registers, USB endpoint reset registers, and WFSYS reset/done bits.

## Control Flow
The header contains no executable code. Macro parameterization by band, queue, and offset lets runtime code address the correct hardware block for MAC timing, MIB stats, DMA rings, power ownership, and USB DMA.

## Dependencies
It depends on kernel bitfield macros and is included by `mt792x.h`, MT7925 `regs.h`, and implementation files.

## Integration Points
MT792x MAC reads MIB/TMAC/AGG registers from here. MT792x DMA uses WFDMA interrupt and global config definitions. USB helpers use UDMA/UWFDMA/endpoint definitions. PCIe PM ownership uses `MT_CONN_ON_LPCTL` and related bits.

## Risks
All definitions are hardware ABI. Incorrect masks can corrupt adjacent fields, and wrong base addresses can affect unrelated subsystems. Shared register names are used by several chips, so changes must account for chip-specific differences handled in code.

## Test/Build Signals
Build validates macro availability. Runtime signals include correct queue debug output, MIB accumulation, DMA enable/disable, PM ownership transitions, USB DMA initialization, and WFSYS reset polling.
