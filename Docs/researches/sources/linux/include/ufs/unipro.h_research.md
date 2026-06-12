# Research: sources/linux/include/ufs/unipro.h

## Purpose
This header defines UniPro/M-PHY attribute IDs, link power modes, gear/rate enums, adaptation/equalization constants, and helper macros used by UFS link configuration.

## Important APIs/Data Structures
It provides TX/RX M-PHY attribute IDs, PA/DL/NL/TL/DME attributes, vendor-specific attributes, timing units, adaptation masks, TX EQ preset/preshoot/deemphasis enums, EOM eye mask enum, power mode enums, gear enums, lane counts, and UniPro version identifiers.

## Control Flow
The UFS host driver reads capability attributes, computes timing/equalization values, sets local/peer DME attributes, changes link power modes, and validates gear/lane/rate choices using these constants.

## Dependencies
It depends on bit macros such as `BIT()` from the broader kernel include environment.

## Integration Points
It integrates with `ufshcd_dme_get/set`, power-mode negotiation, hibern8 timing, TX equalization, eye-monitoring, and platform variant tuning code.

## Risks
Attribute IDs are protocol-defined; wrong values can destabilize the UFS link. Gear-specific adaptation constants must track UFS/UniPro spec evolution. Vendor-specific attributes need careful host scoping.

## Test/Build Signals
Signals include successful link startup, gear switching, hibern8 enter/exit, stable high-speed I/O, and correct DME attribute read/write traces during debug.
