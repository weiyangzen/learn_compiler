# Research: sources/linux/include/linux/regulator/pfuze100.h

## Purpose
This header provides numeric regulator identifiers for the Freescale/NXP PFUZE100, PFUZE200, PFUZE3000, and PFUZE3001 PMIC families. It is a small shared contract between board data, device-tree parsing, and the PFUZE regulator driver.

## Important APIs/data structures
There are no structs or functions. The important data is the set of `#define` IDs such as `PFUZE100_SW1AB`, `PFUZE100_VGEN6`, `PFUZE200_COIN`, `PFUZE3000_VLDO4`, and `PFUZE3001_V33`. `PFUZE100_MAX_REGULATOR` documents the PFUZE100 regulator count.

## Control flow
The header has no runtime control flow. Consumers use these integer IDs as array indices or switch values when selecting regulator descriptors for the specific PFUZE variant.

## Dependencies
It has no includes beyond its guard. The constants are intentionally standalone so they can be used by platform code and regulator driver code without pulling in the full regulator core.

## Integration points
The IDs integrate with PFUZE regulator descriptor tables, platform data, and firmware bindings that need stable per-rail names. They also make variant-specific regulator lists explicit because PFUZE100, PFUZE200, PFUZE3000, and PFUZE3001 do not expose identical rail layouts.

## Risks
The values are ABI-like within the driver: changing an ID can redirect constraints or voltage operations to the wrong regulator. The different variants use overlapping numeric ranges, so code must pair IDs with the correct chip type.

## Test/build signals
Build coverage should include PFUZE regulator drivers and any board files using these constants. Runtime signals include successful PMIC probe, expected regulator names in debug/sysfs views, and correct constraints applied to each variant.
