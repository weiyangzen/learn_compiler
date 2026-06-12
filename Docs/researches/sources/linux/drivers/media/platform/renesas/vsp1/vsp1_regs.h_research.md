# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_regs.h

## Purpose
`vsp1_regs.h` is the VSP1 register map and bitfield definition header. It gives all VSP1 units a shared vocabulary for command registers, interrupts, display lists, read/write pixel formatters, scalers, blending/routing blocks, statistics blocks, UIF, LIF, version registers, and pixel format encodings.

## Important APIs/Data Structures
This file is macro-only. Important families include `VI6_CMD()`, `VI6_STATUS`, WPF and display IRQ macros, display-list control/header/body macros, RPF and WPF register offsets/fields, DPR route and sampling point macros, SRU/UDS register fields, BRU/BRS composition fields, HGO/HGT statistics fields, UIF DISCOM/CRC fields, LIF output fields, IP version fields, and `VI6_FMT_*` hardware pixel-format constants.

## Control Flow
There is no executable control flow. The file shapes control flow indirectly by providing register addresses and bit masks consumed by display-list construction and direct MMIO writes. Indexed macros such as `VI6_WPF_IRQ_ENB(n)`, `VI6_CMD(n)`, and unit offsets allow shared code to target multiple RPF/WPF/UDS/UIF instances.

## Dependencies
The header relies on Linux `BIT()` and basic integer macro usage from included kernel headers through consumers. It is depended on by nearly every VSP1 implementation file.

## Integration Points
`vsp1_pipe.c` uses command/status and format constants. RPF/WPF use source/destination memory, swap, CSC, alpha, crop, rotation, and IRQ macros. SRU/UDS use scaler control fields. UIF uses DISCOM and CRC fields. VSPX uses command/status bits and RPF/WPF/IIF route setup through shared entity code.

## Risks
Register definitions are hardware ABI. A wrong shift, mask, indexed offset, or format value can produce silent image corruption, DMA to wrong addresses, lost interrupts, or hangs. Some macros encode SoC/version distinctions; accidental reuse on unsupported generations can be dangerous.

## Test/Build Signals
Build only catches syntax and missing macro names. Real validation requires hardware streaming tests across RGB/YUV formats, multi-plane DMA, scaling, blending, writeback, statistics/UIF CRC, suspend/resume, and generation-specific formats such as Gen4 10/12-bit inputs.
