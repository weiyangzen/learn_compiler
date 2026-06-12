# Research: sources/linux/arch/arm64/boot/dts/amlogic/amlogic-t7-reset.h

## Purpose
This header defines the much larger reset namespace for Amlogic T7. It covers multimedia, PCIe, display, DSP, NIC, and pipeline bridge resets needed by the T7 DTS hierarchy.

## Important APIs/Data Structures
The API is the extensive set of `RESET_*` macros spanning banks `RESET0` through `RESET6`. Beyond common peripherals, the file encodes T7-specific blocks such as HDMI RX/TX, GE2D, DOS, DSP A/B, multiple PCIe domains, MIPI/DSI, NIC GPV bridges, and pipeline bridge resets like `RESET_BRG_VPUTONOC_PIPEL`. The macro namespace is effectively a hardware inventory indexed by reset number.

## Control Flow
The header contributes values during DTS preprocessing, not runtime execution. Device nodes include symbolic reset IDs, those compile into integer cells in the DTB, and runtime reset operations later traverse from driver consumer to reset-controller provider using the emitted numbers.

## Dependencies
It depends on T7 DTS files, the reset controller binding for the SoC, and accurate alignment with the hardware register-bank layout. Because the file reaches bank 6 and documents many interconnect pipeline resets, it is also indirectly tied to documentation for multimedia and NoC topology.

## Integration Points
Integration is strongest in multimedia and interconnect-heavy DTS fragments, where many distinct IPs require both local functional resets and fabric/bridge resets. This header is therefore a shared vocabulary between board descriptions, SoC includes, and reset-controller-aware drivers.

## Risks
Large reset maps are vulnerable to copy/paste and numbering mistakes, and the consequences are amplified because a wrong ID may still hit a valid but unrelated reset line. The later bridge and pipeline entries are especially risky because their names are structurally similar and hard to validate by inspection alone.

## Test/Build Signals
Build-time success only checks macro resolution. Better signals are successful probe and runtime reset behavior for T7 display, PCIe, DSP, and video blocks, plus any debug output from reset-controller consumers that names the intended line IDs.
