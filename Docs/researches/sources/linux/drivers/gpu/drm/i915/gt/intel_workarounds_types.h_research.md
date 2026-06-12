# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_workarounds_types.h

## Purpose
Defines the compact data model used by i915 workaround code to represent register programming lists for GT, engine, context, and whitelist handling.

## Important APIs/Data Structures
- `struct i915_wa`: one workaround entry. It stores either an `i915_reg_t` or `i915_mcr_reg_t`, clear/set/read masks, and flags for masked-register semantics and MCR access.
- `struct i915_wa_list`: owner metadata and dynamic array for workaround entries, including `gt`, list `name`, `engine_name`, `list`, physical `count`, and logical `wa_count`.

## Control Flow
There is no executable control flow in this header. The implementation initializes `i915_wa_list`, appends sorted `i915_wa` entries, applies them through MMIO or command streamer packets, and frees the list during teardown.

## Dependencies
- Includes `<linux/types.h>` for fixed-width integer types and bitfields.
- Includes `i915_reg_defs.h` for register wrapper types.
- Forward-declares `struct intel_gt`.

## Integration Points
- Shared by the public workaround header and `intel_workarounds.c`.
- Embedded workaround lists in GT and engine structures depend on this type layout.
- MCR-specific fields connect the workaround framework to multicast register steering helpers.

## Risks
- Bitfield flags must stay aligned with implementation assumptions in add/apply/verify paths.
- `reg` and `mcr_reg` share a union; using the wrong accessor when `is_mcr` is set or clear can target the wrong register encoding.
- `count` and `wa_count` have distinct meanings, so diagnostics or allocation code can be misleading if they are confused.

## Test/Build Signals
- Type or layout mistakes surface as compile errors in workaround code or as runtime register programming failures.
- Debug verification reports from workaround application are the practical runtime signal that entries were interpreted correctly.
