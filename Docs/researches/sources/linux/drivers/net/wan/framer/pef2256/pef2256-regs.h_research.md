# Research: sources/linux/drivers/net/wan/framer/pef2256/pef2256-regs.h

## Purpose
`pef2256-regs.h` defines the MMIO register offsets and bitfields used by the Lantiq PEF2256/FALC56 framer driver. It is the hardware register contract consumed by `pef2256.c` for version detection, E1 line setup, system-interface setup, interrupt handling, and carrier status.

## Important APIs and Data Structures
The file is macro-only. It defines command bits (`PEF2256_CMDR_*`), interrupt mask/status registers (`IMR0..5`, `ISR0..5`, `GIS`), framer mode registers (`FMR0..2`), transmit service/spare-word registers, line-interface registers (`LIM0..2`), system-interface registers (`SIC1..3`), clock-mode registers (`CMR1/2`), global config, port config, global counter mode registers, version identification registers (`VSTR`, `WID`), receive status (`FRS0`), and shared AIS/LOS interrupt bits.

Bitfield helper macros use `BIT()`, `GENMASK()`, `FIELD_PREP_CONST()`, and `FIELD_PREP()` to encode register values for coding modes, framing modes, receiver thresholds, clock rates, buffer modes, and version fields.

## Control Flow
This header has no executable control flow. In `pef2256.c`, version detection reads `VSTR` and `WID`; E1 setup writes the `GCM`, `FMR`, `LIM`, `SIC`, `CMR`, `GPC`, `PC`, and service-word registers; the IRQ handler reads `GIS` and `ISRn`; carrier detection reads `FRS0`; and setup clears/masks `IMR2` bits for LOS/AIS.

## Dependencies
It depends on Linux bitfield helpers. Because the register constants target a specific hardware block, values must remain synchronized with the PEF2256 datasheet and with version-specific behavior in `pef2256.c`.

## Integration Points
The header is included directly by `pef2256.c`. Its register names form the integration boundary between regmap MMIO accessors and the hardware. The version macros drive selection between v1.2 and v2.x global counter mode tables, while interrupt and status macros drive framer status notification to HDLC consumers.

## Risks
Wrong bitfield encodings can silently misconfigure a telecom line. Version-specific fields are especially risky because some bits have different meaning or required values between v1.2 and v2.x. There are repeated/overlapping semantic constants, such as data-rate values split across `FMR1` and `SIC1`, that must be applied together. The include path is written as `"linux/bitfield.h"` rather than `<linux/bitfield.h>`, which is unusual but may still resolve depending on include search paths.

## Test and Build Signals
Build signals are successful preprocessing of all `FIELD_PREP_CONST()` expressions and no missing bitfield helper definitions. Runtime signals are correct version text from `VSTR/WID`, successful E1 setup without unsupported-rate errors, LOS/AIS interrupts decoded through `ISR2`, and carrier state matching `FRS0` status.
