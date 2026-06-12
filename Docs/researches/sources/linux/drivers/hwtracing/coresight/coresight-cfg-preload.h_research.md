# Research: sources/linux/drivers/hwtracing/coresight/coresight-cfg-preload.h

## Purpose
This header declares the statically preloaded CoreSight feature and configuration descriptors exported by the preload descriptor source files.

## Important APIs and Data Structures
- `strobe_etm4x` and `afdo_etm4x` are the ETMv4 strobing feature and AutoFDO configuration.
- `gen_etrig_etm4x` and `pstop_etm4x` are the ETMv4 generated-trigger feature and panic-stop configuration.
- All declarations are guarded by `CONFIG_CORESIGHT_SOURCE_ETM4X`.

## Control Flow
The header has no executable flow. Its declarations allow `coresight-cfg-preload.c` to build static arrays of descriptor pointers only when ETMv4 source support is compiled.

## Dependencies
The declarations require the descriptor struct definitions from compilation units that include `coresight-config.h`. The Kconfig guard must match the guards in the files defining the symbols.

## Integration Points
This header connects `coresight-cfg-afdo.c` and `coresight-cfg-pstop.c` to the preload loader. It is included by `coresight-cfg-preload.c`.

## Risks
Guard drift between declarations and definitions can cause link errors or absent preloads. Because the header exposes extern mutable descriptors, accidental writes by consumers would affect global preload behavior.

## Test and Build Signals
Successful builds with ETMv4 enabled validate symbol visibility. A non-ETMv4 build should compile without referencing any of these descriptors.
