# Research: sources/linux/arch/arm/mach-omap2/l4_3xxx.h

## Purpose
Defines OMAP3 L4 CORE firewall region and protection-group identifiers for I2C and Display Subsystem blocks.

## Important APIs/Data Structures
- I2C region constants for `I2C1`, `I2C2`, and `I2C3`, plus their target-agent regions.
- DSS constants including `OMAP3_L4_CORE_FW_DSS_PROT_GROUP`, `..._DSI_REGION`, and per-subblock regions for CORE/DISPC/RFBI/VENC/TA.
- Includes a special-case `OMAP3ES1_L4_CORE_FW_DSS_CORE_REGION` for early OMAP3 ES1 silicon.

## Control Flow
Header only. It serves as a declarative lookup table for firewall-aware code.

## Dependencies
- No direct dependencies beyond standard preprocessing.
- Meaning depends on surrounding code that knows how to apply L4 firewall configuration.

## Integration Points
- Allows family-specific security or display setup code to distinguish between ES1 and later OMAP3 DSS firewall layouts.
- The I2C constants broaden the file beyond display-only use, making it a shared source of L4 firewall identifiers.

## Risks
- Mixed early-silicon and later-silicon definitions increase the chance of using the wrong region on ES1 hardware.
- Sparse headers like this tend to drift out of sync with consumers because the compiler cannot validate numeric correctness.

## Test/Build Signals
- No direct runtime behavior.
- Indirect validation comes from any code that builds against these macros and from successful access to protected peripherals on matching hardware.
