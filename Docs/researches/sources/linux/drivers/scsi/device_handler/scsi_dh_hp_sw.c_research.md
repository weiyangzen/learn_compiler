# Research: sources/linux/drivers/scsi/device_handler/scsi_dh_hp_sw.c

## Purpose
`scsi_dh_hp_sw.c` implements basic HP/COMPAQ MSA active/passive path support for older firmware that requires START STOP UNIT for path activation. It determines whether a path is active or passive with TEST UNIT READY, rejects I/O to passive paths, and activates a passive path by issuing START STOP UNIT.

## Important APIs/Data Structures
- `struct hp_sw_dh_data` stores path state, retry fields, and the associated `scsi_device`.
- Path states are `HP_SW_PATH_UNINITIALIZED`, `HP_SW_PATH_ACTIVE`, and `HP_SW_PATH_PASSIVE`.
- `hp_sw_dh` registers `attach`, `detach`, `activate`, and `prep_fn`.
- `hp_sw_tur()` issues TEST UNIT READY and delegates sense interpretation to `tur_done()`.
- `hp_sw_start_stop()` issues START STOP UNIT with retry definitions for switch-over in progress.

## Control Flow
Attach allocates handler state and calls `hp_sw_tur()`. A successful TUR marks the path active; NOT READY 04/02 marks it passive. If no state is discovered, attach fails as unsupported. Once attached, `hp_sw_prep_fn()` allows only active-path I/O.

Activation calls `hp_sw_tur()` to refresh state. If the path is passive, it calls `hp_sw_start_stop()` to activate the storage processor. The activation callback is invoked with the resulting SCSI_DH status. Detach frees per-device handler data.

## Dependencies
This handler depends on SCSI device-handler registration, `scsi_execute_cmd()`, sense headers, SCSI failure definitions, block request status handling, and basic kernel allocation/module support. It relies on standard TEST UNIT READY and START STOP UNIT commands plus HP/COMPAQ MSA-specific sense behavior.

## Integration Points
- Registers under handler name `"hp_sw"`.
- DM multipath can request it for legacy HP/COMPAQ MSA arrays.
- `prep_fn` blocks passive paths before normal I/O submission.
- Activation callback integration lets the multipath layer continue after START STOP UNIT completes or fails.

## Risks
- The implementation is intentionally simple and hardware-specific; devices not matching the expected NOT READY 04/02 behavior may be misdetected.
- Passive-path I/O is rejected until state refresh, so stale state can cause transient path loss.
- START STOP UNIT can be disruptive on devices that do not implement this failover model.
- Retry fields in the handler data are mostly static, so nuanced backoff or state tracking is limited.

## Test/Build Signals
- Build requires `CONFIG_SCSI_DH_HP_SW`.
- Attach should log whether the path is active or passive.
- Tests should simulate TUR success, NOT READY 04/02 passive detection, START STOP UNIT success, NOT READY 04/03 retry, command failure without valid sense, and detach cleanup.
