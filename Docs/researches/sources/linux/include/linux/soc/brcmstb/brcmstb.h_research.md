# Research: sources/linux/include/linux/soc/brcmstb/brcmstb.h

## Purpose
Provides Broadcom STB SoC ID extraction helpers and optional accessors for family and product IDs supplied by the SoC driver.

## Important APIs/Data Structures
`BRCM_ID(reg)` extracts an ID field from either upper 16 bits or bits 8.. depending on register format. `BRCM_REV(reg)` extracts the low-byte revision. With `CONFIG_SOC_BRCMSTB`, `brcmstb_get_family_id()` and `brcmstb_get_product_id()` are declared; otherwise they return zero.

## Control Flow
Consumers read hardware ID state or call the SoC accessor and branch on family/product/revision. The header itself only provides extraction helpers and stubs.

## Dependencies
Includes `<linux/kconfig.h>` for `IS_ENABLED` and assumes normal integer types from consumers.

## Integration Points
Broadcom STB platform, reset, clock, and peripheral drivers can use these helpers for variant-specific behavior.

## Risks
The disabled fallback value is zero, so consumers must not treat zero as a valid configured ID without context. Misinterpreting ID register format can select wrong quirks.

## Test/Build Signals
Build signals include enabled and disabled `CONFIG_SOC_BRCMSTB`. Runtime signals include expected family/product IDs and revision-specific paths on known boards.
