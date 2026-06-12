# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_capture_types.h

## Purpose

This header defines the descriptor types used by the GuC capture module to describe which MMIO registers firmware should capture and how host-side printing should interpret them.

## Important APIs/Data Structures

- `enum capture_register_data_type` identifies `REG_32BIT`, `REG_64BIT_LOW_DW`, and `REG_64BIT_HI_DW` entries.
- `struct __guc_mmio_reg_descr` describes one register: `struct xe_reg reg`, data type, GuC flags, mask, cached DSS id for steered registers, and printable register name.
- `struct __guc_mmio_reg_descr_group` groups a descriptor list with register count, PF/VF owner, capture type, and capture engine class.

## Control Flow

There is no executable flow in this header. `xe_guc_capture.c` builds static and dynamic arrays of these descriptors, converts them to firmware-facing `struct guc_mmio_reg` lists for ADS, uses them to read registers manually, and uses descriptor order to print captured register values.

## Dependencies

The header includes Linux types and Xe register definitions from `regs/xe_reg_defs.h`. It forward-declares `struct xe_guc` but does not expose capture state internals.

## Integration Points

Descriptor groups are consumed by ADS list population, capture-size calculation, runtime capture parsing, manual engine snapshot capture, and devcoredump printing. The `flags` field carries GuC register-set steering bits used by both firmware and host manual reads.

## Risks

64-bit registers require two consecutive descriptors in low/high order. Wrong ordering triggers warnings and can produce incorrect devcoredump output. `regname` may be NULL for incomplete 64-bit pairs and should only be printed where meaningful. Steering metadata must match topology-derived group/instance values.

## Test/Build Signals

Compilation validates descriptor field use across capture code. Runtime signals include snapshot print warnings for malformed 64-bit descriptor ordering and correct named register output in devcoredumps.
