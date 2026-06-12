# Research: sources/linux/drivers/media/platform/ti/omap3isp/gamma_table.h

## Purpose
Contains the default gamma lookup table for OMAP3 ISP preview processing. The file is data-only and is meant to be included inside a table initializer.

## Important APIs/data structures
- Provides a monotonic sequence of 8-bit gamma output values from 0 through 255.
- It has no include guard, symbols, or functions, indicating raw initializer use.
- The table represents a default curve shared by color components according to the file header.

## Control flow
- There is no runtime control flow in this file. It contributes compile-time data to whichever preview module array includes it.

## Dependencies
Depends on the including source file for the array declaration, element type, and size validation. It is part of the broader OMAP3 ISP preview configuration data.

## Integration points
The preview engine consumes the table to configure gamma correction in the camera pipeline. It is downstream of CCDC capture and upstream of resizer/video output paths in the OMAP3 ISP media graph.

## Risks
As a raw initializer, structural edits can break compilation or silently change gamma behavior. Value changes can affect image brightness/contrast globally and are not self-documenting without external image-quality validation.

## Test/build signals
Compilation of the preview module validates syntax and table size through the including declaration. Runtime signals include expected gamma-corrected image output and absence of preview configuration failures.
