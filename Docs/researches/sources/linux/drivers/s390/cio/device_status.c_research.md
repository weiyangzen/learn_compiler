# Research: sources/linux/drivers/s390/cio/device_status.c

## Purpose
`device_status.c` accumulates interrupt response block status for CCW devices and starts basic SENSE when a unit check lacks concurrent sense data. It normalizes partial/intermediate channel status into the device-private IRB delivered to drivers.

## Important APIs and Data Structures
- Provides `ccw_device_accumulate_irb()`, `ccw_device_do_sense()`, `ccw_device_accumulate_basic_sense()`, and `ccw_device_accumulate_and_sense()`.
- Uses `struct irb`, command-mode SCSW fields, ESW/ECW data, subchannel logout information, and `cdev->private->flags.dosense/doverify`.
- Uses the static subchannel `sense_ccw` from `io_subchannel_dma_area`.

## Control Flow
- Accumulation ignores IRBs without status-pending and logs channel/interface control checks.
- Path-not-operational status updates SCHIB path masks and schedules later verification through `flags.doverify`.
- Command-mode solicited IRBs merge function control, status control, device/subchannel status, residual count, ECW, ESW, and address fields into the private IRB.
- Unit check without concurrent sense sets `dosense`; `ccw_device_do_sense()` starts `CCW_CMD_BASIC_SENSE` when the device/subchannel is no longer active.
- Basic sense completion marks sense data valid and clears `dosense`, while preserving path-verification-required state.

## Dependencies
- Depends on SCSW/IRB architecture macros, low-level `cio_start()`, `cio_update_schib()`, FSM event injection, and the static DMA area in `io_sch.h`.
- Uses CIO debug logging for serious channel status.

## Integration Points
- `device_fsm.c` calls these helpers from normal online interrupt handling and W4SENSE handling.
- Device drivers observe the accumulated IRB through their `cdev->handler`.
- Path verification is triggered indirectly when status reports path-not-operational or PVRF.

## Risks
- Validity rules for ESW/ECW fields are architecture-specific; copying too much or too little can mislead upper drivers.
- Basic sense is deferred while activity bits are set; incorrect activity interpretation can drop or duplicate sense processing.
- Transport-mode IRBs are copied wholesale and bypass command-mode accumulation, so mixed-mode handling must remain explicit.

## Test/Build Signals
- Build requires command SCSW field names and SENSE constants from s390 headers.
- Runtime tests should include unit check with concurrent sense, unit check requiring basic sense, channel-control checks, path-not-operational reporting, transport-mode IRBs, clear-function status, and PVRF-triggered verification.
