# Research: sources/linux/drivers/gpu/drm/i915/display/intel_gvt_api.h

## Purpose
Declares the exported i915 display helper API used by GVT code to query display-device offsets, MMIO base, and pipe validity.

## Important APIs/Data Structures
- Declares pipe, transcoder, cursor offset helpers, display MMIO base helper, and pipe validity helper.
- Forward declares `enum pipe`, `enum transcoder`, and `struct intel_display`.

## Control Flow
No executable logic. The header defines the ABI that external GVT namespace consumers use instead of open-coding display register layout macros.

## Dependencies
Uses Linux integer/bool types and forward declarations.

## Integration Points
Included by GVT-related code and implemented by `intel_gvt_api.c` with `EXPORT_SYMBOL_NS_GPL`.

## Risks
Because these are exported symbols, renaming or changing signatures affects out-of-file/module users. The header intentionally stays tiny to limit exposed display internals.

## Test/Build Signals
Compile/link coverage through GVT users and namespace imports. Runtime coverage is virtualization paths querying valid pipe and MMIO offsets.
