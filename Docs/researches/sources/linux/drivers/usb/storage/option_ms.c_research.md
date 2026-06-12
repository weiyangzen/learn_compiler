# Research: sources/linux/drivers/usb/storage/option_ms.c

## Purpose
`option_ms.c` implements the ZeroCD mode-switch helper for Option mobile broadband devices. It verifies that an ambiguous USB mass-storage function is an Option device and, depending on a module parameter, either forces modem mode or leaves the mass-storage CD-ROM mode available.

## Important APIs/Data Structures
- `option_zero_cd` is the module parameter controlling behavior: `ZCD_FORCE_MODEM` by default or `ZCD_ALLOW_MS`.
- `option_inquiry()` sends a hand-built Bulk-Only INQUIRY command block and checks the returned vendor string for `Option` or `ZCOPTION`.
- `option_rezero()` sends a hand-built Bulk-Only REZERO-style mode-switch command and drains optional response and CSW data.
- `option_ms_init()` is the exported init entry point declared in `option_ms.h`.

## Control Flow
- `option_ms_init()` logs entry and first calls `option_inquiry()` to avoid switching non-Option devices with reused IDs.
- If vendor matching fails or is indeterminate, initialization returns success with no action.
- If the module parameter requests forced modem mode, `option_rezero()` sends the switch command, errors are logged, and `option_ms_init()` returns `-EIO` to stop mass-storage binding after the mode switch.
- If the parameter allows mass storage, the function leaves the device in CD-ROM mode and returns success.

## Dependencies
- Uses usb-storage bulk transfer helpers and `struct us_data` pipes.
- Uses the local `option_ms.h` declaration for integration with unusual-device init tables.
- Uses kernel module parameters and allocation helpers for temporary command/response buffers.

## Integration Points
- Intended to be referenced by an unusual-device entry as an init function.
- Operates before normal storage access so the device can re-enumerate as a modem function.
- Uses raw Bulk-Only command wrappers rather than the normal SCSI dispatch path.

## Risks
- The command blocks are literal byte arrays, so any device protocol variation requires careful update.
- `option_rezero()` ignores the optional response contents and the CSW result, so mode-switch success is inferred mainly from transfer success.
- Returning `-EIO` after forcing modem mode is intentional but can look like an init failure in logs.
- Vendor detection depends on returned INQUIRY data offsets and strings.

## Test/Build Signals
- Build signals include `option_ms_init()` matching the header declaration and successful module parameter registration.
- Runtime debug output distinguishes non-Option devices, genuine Option devices, forced modem mode, and allowed mass-storage mode.
- Tests should cover both module parameter modes, ambiguous ID handling, INQUIRY short/failure cases, and device re-enumeration after the switch command.
