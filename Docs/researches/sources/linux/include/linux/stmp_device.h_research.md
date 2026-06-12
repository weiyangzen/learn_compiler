# Research: sources/linux/include/linux/stmp_device.h

## Purpose
This header provides register offset conventions and a reset helper declaration for STMP platform devices.

## Important APIs/Data Structures
Important macros are `STMP_OFFSET_REG_SET`, `STMP_OFFSET_REG_CLR`, and `STMP_OFFSET_REG_TOG`, representing set/clear/toggle register offsets. The key API is `stmp_reset_block(void __iomem *)`.

## Control Flow
There is no inline implementation. Drivers use the offset macros to access write-one set/clear/toggle register aliases and call `stmp_reset_block()` to reset a hardware block at a mapped MMIO base.

## Dependencies
It depends on I/O memory pointer annotations and STMP hardware register layout conventions.

## Integration Points
STMP SoC device drivers use this header for shared register manipulation and hardware-block reset sequencing.

## Risks
Risks include applying set/clear/toggle offsets to blocks that do not implement that register layout, passing an invalid MMIO base to reset, and missing required clock/reset ordering outside this helper.

## Test/Build Signals
Signals include STMP platform driver builds, hardware reset smoke tests, MMIO access validation, and driver probes that rely on set/clear/toggle register aliases.
