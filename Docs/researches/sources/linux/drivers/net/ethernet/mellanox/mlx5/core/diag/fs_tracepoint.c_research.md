# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.c

## Purpose
Implements flow-steering tracepoint helper formatting for match criteria, masked header fields, actions, and destinations.

## Important APIs/Data Structures
- `parse_fs_hdrs()` formats enabled outer/misc/inner match masks and values.
- `parse_fs_dst()` formats flow destinations and optional counter IDs.
- Local `MASK_VAL*` and `PRINT_MASKED_VAL*` macros extract and print only masked fields.

## Control Flow
Tracepoint print hooks pass match criteria/value buffers to `parse_fs_hdrs()`. The function conditionally walks enabled header sections and emits only fields whose mask/value intersection is nonzero. Destination printing switches on destination type and appends counter metadata.

## Dependencies
Depends on `fs_tracepoint.h`, `fs_core.h` data layouts, mlx5 IFC field macros, trace sequences, and stringify helpers.

## Integration Points
Used by flow-steering trace events for table, group, FTE, and rule lifecycle diagnostics.

## Risks
Formatting is tightly coupled to firmware bit layouts; wrong field extraction produces misleading traces without functional failure. Only selected fields are printed, so absence from trace output does not mean absence from hardware state.

## Test/Build Signals
Compile validates field names against mlx5 IFC definitions. Runtime signal is readable fs trace output when flow-steering objects are added, changed, or deleted.
