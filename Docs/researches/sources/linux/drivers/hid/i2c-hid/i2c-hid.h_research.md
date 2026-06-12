# Research: sources/linux/drivers/hid/i2c-hid/i2c-hid.h

## Purpose
This header defines the local contract between HID-over-I2C wrapper drivers, the shared core, and optional DMI quirks. It lets platform-specific drivers supply power sequencing while keeping protocol handling centralized.

## Important APIs/Data Structures
- `struct i2chid_ops` exposes optional `power_up`, `power_down`, `shutdown_tail`, and `restore_sequence` callbacks to the core.
- `i2c_hid_core_probe()`, `i2c_hid_core_remove()`, and `i2c_hid_core_shutdown()` are the wrapper-facing lifecycle functions.
- `i2c_hid_core_pm` is the shared PM operations table wrappers attach to their drivers.
- DMI helpers return descriptor overrides, report descriptor overrides, and HID quirk bits when `CONFIG_DMI` is enabled.
- Non-DMI inline stubs keep callers simple by returning `NULL` or `0`.

## Control Flow
Wrapper drivers instantiate their private state, fill an embedded `i2chid_ops`, and call `i2c_hid_core_probe()` with the I2C client, descriptor register address, and initial quirks. During core operation, the core calls the optional power/shutdown/restore callbacks if present. DMI helper calls are compiled either to real lookup functions or stubs depending on configuration.

## Dependencies
- Linux I2C type declarations.
- The full `struct i2c_hid_desc` is defined privately in the core C file but referenced through pointers for DMI override helpers.
- Wrapper implementations in the same directory include this header for the shared ABI.

## Integration Points
- Used by `i2c-hid-core.c`, `i2c-hid-dmi-quirks.c`, and OF/vendor wrapper drivers.
- Exposes a single PM table so wrappers do not duplicate suspend/resume behavior.
- Allows ACPI/OF/vendor code to provide board-specific power details without knowing HID-over-I2C command encoding.

## Risks
- `struct i2c_hid_desc` is forward-referenced through helper prototypes but defined in the core; layout users must stay coordinated.
- `i2chid_ops` callbacks are optional, so core paths must tolerate missing power hooks.
- Wrapper code must keep the `ops` storage alive for the lifetime of the core device.

## Test/Build Signals
- `CONFIG_DMI` gates real DMI helpers versus inline stubs.
- Compile-time users validate the exported core lifecycle and PM symbol declarations.
- Wrapper module builds fail quickly if the core contract changes.
