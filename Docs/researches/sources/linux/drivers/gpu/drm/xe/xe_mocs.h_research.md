# Research: sources/linux/drivers/gpu/drm/xe/xe_mocs.h

## Purpose
`xe_mocs.h` declares the public interface for initializing and dumping Xe MOCS state.

## Important APIs/Data Structures
The header declares `xe_mocs_init_early()`, `xe_mocs_init()`, and `xe_mocs_dump()`. It forward-declares `drm_printer` and `xe_gt`; no MOCS table internals are exposed.

## Control Flow
GT setup can call early init to populate cache indices, then call full init to program hardware registers. Debug paths call dump with a DRM printer.

## Dependencies
The interface depends on GT ownership and DRM printer output but avoids including their full definitions.

## Integration Points
This header is consumed by GT initialization, migration or VM code needing MOCS indices, and debugfs/sysfs-style dump paths.

## Risks
Call order matters: `xe_mocs_init_early()` supplies indices before full register programming. Dump callers must ensure runtime PM and forcewake behavior in the implementation is acceptable for their context.

## Test/Build Signals
KUnit tests are included from the C file in test builds. Normal build coverage catches only API signature mismatches because the header has no inline behavior.
