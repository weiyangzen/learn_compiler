# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvrm/nvtypes.h

## Purpose
This header provides minimal NVIDIA RM-style type/alignment compatibility macros for Nouveau code that consumes imported RM/GSP-facing structures. It keeps alignment annotations centralized without pulling in proprietary RM headers.

## Important APIs/Data Structures
- Macros/constants: `__NVRM_NVTYPES_H__`, `NV_ALIGN_BYTES`, `NV_DECLARE_ALIGNED`.

## Control Flow
There is no runtime control flow. Consumers include the header to apply `NV_DECLARE_ALIGNED` and `NV_ALIGN_BYTES` consistently when declaring RM-compatible data.

## Dependencies
- Includes: No direct `#include` directives; it relies on forward declarations and types supplied by includers..

## Integration Points
Integrated by RM/GSP-facing headers that need NVIDIA-style alignment annotations while still compiling as normal kernel C.

## Risks
The main risk is layout drift: alignment macros must match the expectations of imported RM/GSP structures, or firmware/RM command payloads can be mispacked without obvious compiler errors.

## Test/Build Signals
Build coverage is the primary signal: RM/GSP-facing structures must compile with the expected alignment attributes on the target compiler. There are no runtime tests in this header.
