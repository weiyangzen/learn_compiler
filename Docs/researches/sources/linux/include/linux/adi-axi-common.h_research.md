# Research: sources/linux/include/linux/adi-axi-common.h

## Purpose
This header centralizes common register offsets, version encoding, and FPGA info decoding for Analog Devices AXI IP cores.

## Important APIs/Data Structures
It defines version and FPGA info register offsets, `ADI_AXI_PCORE_VER()` packing, major/minor/patch extractors, `adi_axi_pcore_ver_gteq()`, FPGA technology/family/speed-grade extractors, and enums for known FPGA classifications.

## Control Flow
Drivers read hardware version or FPGA info registers, decode fields through macros, and gate feature use through the version comparison helper.

## Dependencies
It depends on Linux integer types and boolean support.

## Integration Points
ADI AXI peripheral drivers include this to interpret common HDL core metadata consistently.

## Risks
Version comparison only checks major/minor and ignores patch. Misinterpreting register endianness or field layout would cause wrong feature gating.

## Test/Build Signals
Build signals are ADI driver compilation. Runtime signals include correct feature detection from known version registers and decoded FPGA family/speed reporting.
