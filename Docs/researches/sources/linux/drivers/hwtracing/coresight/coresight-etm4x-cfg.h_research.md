# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm4x-cfg.h

## Purpose
This header defines ETMv4-specific resource identifiers for the CoreSight configuration framework and declares the registration entry point used by the ETMv4 core driver.

## Important APIs/Data Structures
Resource IDs include `ETM4_CFG_RES_CTR`, `ETM4_CFG_RES_CMP`, comparator pair IDs, selector IDs, `ETM4_CFG_RES_SEQ`, and `ETM4_CFG_RES_TS`. `ETM4_CFG_RES_MASK` provides the low-nibble resource mask.

The only function declaration is `int etm4_cscfg_register(struct coresight_device *csdev);`.

## Control Flow
The header has no runtime control flow. It provides the constants and registration prototype consumed by ETMv4 core and configuration code.

## Dependencies
It includes `coresight-config.h` for generic configuration framework types and `coresight-etm4x.h` for ETMv4 device definitions.

## Integration Points
`coresight-etm4x-core.c` includes this header and calls `etm4_cscfg_register()` during device registration. Configuration descriptors can use the ETMv4 resource constants to describe resource requirements in a generation-specific way.

## Risks
The resource IDs are part of the ETMv4 cscfg feature contract. Changing values can break existing configuration descriptors. The compact mask means new resource IDs must avoid collisions within the masked range.

## Test/Build Signals
Build validation is straightforward: ETMv4 core and cfg implementation must include this header without circular dependency problems, and `etm4_cscfg_register()` must resolve at link time. Runtime validation is indirect through successful ETMv4 cscfg feature registration and activation.

