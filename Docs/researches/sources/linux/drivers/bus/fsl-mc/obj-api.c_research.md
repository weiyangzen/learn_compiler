# Research: sources/linux/drivers/bus/fsl-mc/obj-api.c

## Purpose
Implements generic open/close/reset helpers for MC objects whose firmware modules share the common object-command pattern.

## Important APIs/data structures
- `fsl_mc_obj_open()`: maps an object type string to an `OPEN` command ID, sends the command, and returns the firmware token.
- `fsl_mc_obj_close()`: sends the generic object close command.
- `fsl_mc_obj_reset()`: sends the generic object reset command.
- `fsl_mc_get_open_cmd_id()`: local table mapping object type strings like `dprc`, `dpni`, `dpio`, `dpmcp`, `dpdbg` to command IDs.
- `struct fsl_mc_obj_cmd_open`: single-field payload used by `OPEN`.

## Control flow
- `fsl_mc_obj_open()` looks up the object-specific command ID by string; unknown types return `-ENODEV`.
- It constructs an `mc_command`, fills the object ID payload, calls `mc_send_command()`, and extracts the returned token from the response header.
- `fsl_mc_obj_close()` and `fsl_mc_obj_reset()` only need command headers with the supplied token and flags, then delegate to `mc_send_command()`.

## Dependencies
- Generic MC transport from `mc-sys.c`.
- Command ID macros and payload structs from `fsl-mc-private.h`.
- Public MC types from `<linux/fsl/mc.h>`.

## Integration points
- Higher-level MC object drivers can use these wrappers instead of object-specific open/close/reset code when the generic object API is sufficient.
- UAPI validation in `fsl-mc-uapi.c` understands matching generic command classes.

## Risks
- Type-to-command-ID lookup is string-based and manually maintained; new object types must be added here or generic open fails.
- Unknown types return `-ENODEV` even if firmware would support them through a newer command ID.
- Reset semantics are delegated entirely to firmware; there is no local safety logic around object state.

## Test/build signals
- All three helpers are `EXPORT_SYMBOL_GPL()`, indicating intended reuse by other MC drivers.
- Runtime validation is straightforward: successful open yields a token, and close/reset return the status from `mc_send_command()`.
- Failures typically present as `-ENODEV` for unmapped types or propagated firmware transport errors.
