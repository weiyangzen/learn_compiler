# Research: sources/linux/arch/arm64/boot/dts/freescale/imx8mp-aipstz.h

## Purpose
This header defines AIPSTZ access-control constants for i.MX8MP. It gives DTS authors symbolic values for master/peripheral security attributes and for identifying specific bus masters such as the Cortex-A53 cluster, CM7, DSP, and DMA engines.

## Important APIs/Data Structures
Important macros include the consumer type selectors `IMX8MP_AIPSTZ_MASTER` and `IMX8MP_AIPSTZ_PERIPH`, configuration-bit macros for master (`IMX8MP_AIPSTZ_MPL`, `MTW`, `MTR`, `MBW`) and peripheral (`TP`, `WP`, `SP`, `BW`) access control, and master IDs such as `IMX8MP_AIPSTZ_EDMA`, `CA53`, `SDMA2`, `SDMA3`, `HIFI4`, and `CM7`. The data structure is a compact symbolic representation of AIPSTZ policy inputs.

## Control Flow
The header has no runtime logic. DTS files or includes embed these macros in security or bus-access configuration properties, dtc resolves them to integers, and firmware or Linux drivers that understand the AIPSTZ binding later apply the resulting policy to hardware registers.

## Dependencies
It depends on an i.MX8MP AIPSTZ binding definition and on synchronized interpretation of the bit fields by the relevant low-level driver or firmware interface. The master ID numbering must match the hardware manual exactly.

## Integration Points
Integration is narrower than pinctrl or reset headers but potentially more security-sensitive. The constants sit at the boundary where device-tree policy can influence which initiators may access which bus regions and under what protection rules.

## Risks
Security and access-control constants are unforgiving. Wrong bit definitions or master IDs can open access that should be blocked or block traffic that a subsystem needs to boot. Because the values are small integers and bitmasks, mistakes are unlikely to be caught by dtc alone.

## Test/Build Signals
Build-time signals are limited to macro resolution. Meaningful validation comes from AIPSTZ-aware boot flows, successful initialization of affected masters, and, where available, tests that intentionally exercise protected and unprotected bus transactions.
