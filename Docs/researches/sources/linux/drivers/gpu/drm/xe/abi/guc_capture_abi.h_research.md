# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_capture_abi.h

## Purpose
This header describes the GuC state capture ABI: register lists that the host programs into GuC and capture records that GuC writes back after engine, GuC, or global state capture events.

## Important APIs/data structures
- `enum guc_capture_list_index_type`, `enum guc_state_capture_type`, and `enum guc_capture_list_class_type` classify capture lists and capture targets.
- `struct guc_mmio_reg` records offset, flags, mask, and value for one MMIO register.
- `struct guc_mmio_reg_set` and `struct guc_debug_capture_list` package MMIO entries behind `struct guc_debug_capture_list_header`.
- `struct guc_state_capture_header_t`, `struct guc_state_capture_t`, and `struct guc_state_capture_group_header_t` describe firmware-produced capture payloads.
- Bit macros such as `GUC_REGSET_MASKED`, `GUC_REGSET_STEERING_NEEDED`, and `GUC_STATE_CAPTURE_HEADER_*` define encoded fields.

## Control flow
There is no executable logic. Host code prepares capture lists using the list and class enums, GuC consumes the register-list format, and later GuC emits grouped capture records whose headers describe VFID, capture type, engine class/instance, and entry count before the captured register values.

## Dependencies
The header only includes `<linux/types.h>`. It depends on kernel fixed-width integer types and on callers understanding GuC engine classes and steering semantics.

## Integration points
It integrates GuC error-state capture setup, engine reset diagnostics, and debug collection paths with the firmware format. Capture parsers use the header and group structures to iterate variable-length arrays safely.

## Risks
Several structures end with flexible arrays, so consumers must validate buffer sizes before indexing entries. Steering and masked-register flags alter the meaning of mask/value fields. A mismatch between programmed list class and engine class can produce missing or misleading error captures.

## Test/build signals
Compile signals are consumers accepting the packed capture structures and enums. Runtime validation comes from GuC accepting capture lists and from captured error state containing the expected number of register entries for global, GuC, and engine classes.
