# Research: sources/linux/drivers/mtd/maps/physmap-gemini.h

## Purpose
This header declares the Gemini physmap OF helper and provides a no-op fallback when Gemini support is not built.

## Important APIs/Data Structures
The API is `of_flash_probe_gemini(struct platform_device *pdev, struct device_node *np, struct map_info *map)`. It returns an integer status and may customize the supplied `map_info`.

## Control Flow
When `CONFIG_MTD_PHYSMAP_GEMINI` is enabled, callers link to the real implementation in `physmap-gemini.c`. Otherwise the static inline fallback returns `0`, allowing generic physmap initialization to continue unchanged.

## Dependencies
The header depends on OF declarations and MTD `map_info`. The real implementation additionally depends on platform-device definitions; this header's prototype uses `struct platform_device` without requiring full local behavior.

## Integration Points
`physmap-core.c` includes this header and calls the helper unconditionally in OF initialization. The fallback keeps the call site simple and avoids preprocessor conditionals in the core file.

## Risks
If the fallback is used accidentally on Gemini hardware, the driver will not install pinctrl-aware map operations or validate global flash status. Header/prototype mismatch with the implementation would break the composite `physmap` build.

## Test/Build Signals
Build tests should cover both enabled and disabled `CONFIG_MTD_PHYSMAP_GEMINI` states. Runtime behavior with the fallback has no Gemini-specific logs.
