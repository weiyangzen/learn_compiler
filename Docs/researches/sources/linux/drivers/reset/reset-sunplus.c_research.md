# Research: sources/linux/drivers/reset/reset-sunplus.c

## Purpose
Implements the Sunplus SP7021 reset controller and registers it as a restart handler for system reset.

## Important APIs/Data Structures
`sp_resets[]` maps logical reset IDs to hardware bit positions across HIWORD-mask registers. `struct sp_reset` stores `reset_controller_dev` and the MMIO base. Reset ops provide assert, deassert, and status.

## Control Flow
Probe maps the reset register range, sets `nr_resets` from resource size times 16 bits per HIWORD-mask register, registers the reset controller, then registers a `SYS_OFF_MODE_RESTART` handler. Updates compute register index and bit shift from `sp_resets[id]`, write a high-word mask plus requested value, and status reads the active bit. Restart toggles reset ID 0.

## Dependencies
Depends on platform MMIO resources, reset-controller core, reboot/sys-off APIs, and HIWORD-mask register semantics.

## Integration Points
The compatible string is `sunplus,sp7021-reset`. Reset consumers use logical IDs corresponding to the sparse `sp_resets[]` map. The sys-off integration lets this controller drive platform restart.

## Risks
The reset count is derived from resource size, while valid IDs are only those present in `sp_resets[]`; a consumer ID beyond the map would read past the array. Restart assumes reset ID 0 is the correct global reset line.

## Test/Build Signals
Build should cover reset and reboot APIs. Runtime signals include successful reset-controller and sys-off registration, plus visible bit changes in the HIWORD-mask registers.
