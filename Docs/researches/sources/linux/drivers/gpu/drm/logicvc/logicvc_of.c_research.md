# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_of.c

## Purpose
Provides device-tree property parsing for LogiCVC display and layer configuration, including string-to-value conversion, optional boolean properties, range checks, and layer-node identification.

## Important APIs/Data Structures
Important APIs are `logicvc_of_property_parse_u32()`, `logicvc_of_property_parse_bool()`, and `logicvc_of_node_is_layer()`. The key data is the static `logicvc_of_properties` table plus string-value tables for display interface, display colorspace, layer colorspace, and layer alpha mode.

## Control Flow
U32 parsing checks property index bounds, rejects missing non-optional properties, converts strings through a lookup table when present or reads numeric u32 otherwise, applies optional range checks, and writes the target. Boolean parsing reads the named OF property or returns false for invalid indexes. Layer detection matches node name `layer`.

## Dependencies
Depends on DRM logging, OF property APIs through included headers, and constants from `logicvc_drm.h` and `logicvc_layer.h`.

## Integration Points
Consumed by main config parsing in `logicvc_drm.c` and per-layer parsing in `logicvc_layer.c`.

## Risks
The property table currently restricts layer colorspace range to RGB only even though a YUV constant exists. Missing optional booleans default false. String tables include only LVDS names for display interface, so other enum values must come from numeric properties only if supported by table/range rules.

## Test/Build Signals
Build signal is successful compile with OF APIs. Runtime signals include clear `-ENODEV`, `-EINVAL`, or `-ERANGE` failures for malformed device trees and successful layer/config discovery for valid nodes.
