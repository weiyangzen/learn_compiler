# Research: sources/linux/include/linux/soc/sunxi/sunxi_sram.h

## Purpose
Declares Allwinner Sunxi SRAM controller claim/release helpers for devices that need exclusive access to shared SRAM regions.

## Important APIs/Data Structures
The APIs are `sunxi_sram_claim(struct device *dev)` and `sunxi_sram_release(struct device *dev)`.

## Control Flow
A device driver claims its SRAM region before using hardware that depends on it and releases the claim when the device is disabled or removed.

## Dependencies
Depends on device relationships to SRAM controller data, usually via devicetree.

## Integration Points
Sunxi display, video, crypto, or other SRAM-backed hardware drivers can coordinate shared SRAM ownership through these helpers.

## Risks
Failing to claim can allow conflicting users; failing to release can block other devices. Claiming must happen before programming hardware paths that assume SRAM mapping.

## Test/Build Signals
Build signals are Sunxi SRAM clients compiling. Runtime signals include successful exclusive claims, expected failure on conflicting claims, and clean release.
