# Research: sources/linux/arch/arm/mach-s3c/gpio-samsung.h

## Purpose
Serves as the thin umbrella header for Samsung GPIO numbering on S3C64XX.

## Important APIs/Data Structures
- Its only job here is to include `gpio-samsung-s3c64xx.h`.

## Control Flow
No runtime flow.

## Dependencies
Depends entirely on the included S3C64XX numbering header.

## Integration Points
Used by many Samsung machine files as the stable include path for GPIO numbering definitions.

## Risks
Low local complexity, but the include indirection means broader code assumes this header will continue to map to the correct SoC-specific numbering scheme.

## Test/Build Signals
Compile-time inclusion success is the only direct signal.
