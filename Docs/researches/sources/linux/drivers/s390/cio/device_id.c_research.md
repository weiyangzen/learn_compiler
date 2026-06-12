# Research: sources/linux/drivers/s390/cio/device_id.c

## Purpose
`device_id.c` performs CCW device SENSE ID recognition. It builds the SENSE ID channel program, validates the returned identification block, and supplies a z/VM `diag 0x210` fallback when ordinary SENSE ID fails.

## Important APIs and Data Structures
- Exposes `ccw_device_sense_id_start(struct ccw_device *cdev)`.
- Uses `struct senseid` and the internal `struct ccw_request` from `io_sch.h`.
- Uses `struct diag210` data and a local VM device mapping table in `diag210_to_senseid()`.
- Constants: `SENSE_ID_RETRIES`, `SENSE_ID_TIMEOUT`, `SENSE_ID_MIN_LEN`, and `SENSE_ID_BASIC_LEN`.

## Control Flow
- `ccw_device_sense_id_start()` clears previous sense data, fills an internal CCW with `CCW_CMD_SENSE_ID`, initializes retry/timeout/path-mask request fields, and starts the request.
- `snsid_check()` examines residual count and content, restarts incomplete recognition with `-EAGAIN`, rejects incompatible data, and marks extended Sense-ID availability via `flags.esid`.
- `snsid_callback()` logs the final identity; on z/VM, failed SENSE ID can fall back to `diag210_get_dev_info()`.
- Completion is reported back to the device FSM through `ccw_device_sense_id_done()`.

## Dependencies
- Depends on the generic CCW request engine (`ccw_request_start()` and callbacks), device FSM completion, `machine_is_vm()`, `diag210()`, and CIO debug logging.
- Uses DMA-address conversion for the SENSE ID buffer in `cdev->private->dma_area`.

## Integration Points
- The FSM starts this file during initial recognition and disconnected reprobe.
- `device_ops.c` later consumes extended Sense-ID CIWs through `ccw_device_get_ciw()`.
- QDIO setup depends indirectly on CIW discovery for establish/activate queue commands.

## Risks
- Incorrect residual-count handling can accept partial SENSE ID data or loop unnecessarily.
- z/VM fallback only applies to subchannel set 0, so nonzero SSIDs rely entirely on normal SENSE ID.
- The local VM mapping is intentionally narrow; unknown virtual device class/type pairs become `-ENODEV`.

## Test/Build Signals
- Compile together with `io_sch.h` and the CCW request engine because this file relies on packed request callbacks.
- Useful runtime signals are `snsid` CIO trace entries and log lines showing `cu_type/cu_model/dev_type/dev_model`, including the `(diag210)` suffix for VM fallback.
- Test cases should cover valid extended SENSE ID, incomplete data restart, incompatible reserved byte, timeout propagation, and VM fallback mapping.
