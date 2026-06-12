# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_mp1_v13_0.h

## Purpose
`ras_mp1_v13_0.h` declares the MP1 v13 RAS ops table exported to the generic MP1 adapter.

## Important APIs/Data Structures
The only exported symbol is `mp1_ras_func_v13_0`, a `const struct ras_mp1_ip_func`. It contains the v13 implementations for valid MCA bank count and bank register dump.

## Control Flow
The header has no flow. `ras_mp1.c` selects this table during hardware init for supported MP1 13.x IP versions.

## Dependencies
It includes `ras_mp1.h`, so it depends on the generic MP1 callback structure declaration.

## Integration Points
`ras_mp1_v13_0.c` defines the object; `ras_mp1.c` references it from the version selector.

## Risks
The header is minimal, so generation-specific behavior is entirely hidden in the `.c` file. Adding new v13 operations would require expanding the generic `ras_mp1_ip_func` structure first.

## Test/Build Signals
Build should catch missing definition or signature mismatch for `mp1_ras_func_v13_0`. Version-selection tests should verify every intended v13 IP maps to this table.
