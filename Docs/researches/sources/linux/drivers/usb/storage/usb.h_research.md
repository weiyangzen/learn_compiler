# Research: sources/linux/drivers/usb/storage/usb.h

## Purpose
This is the main internal header for the classic usb-storage core. It defines the per-device `struct us_data`, unusual-device metadata, dynamic driver flags, function pointer types, power-management hooks, host conversion helpers, and exported core probe/disconnect APIs.

## Important APIs/Data Structures
- `struct us_unusual_dev` stores table metadata: vendor/product names, protocol override, transport override, and optional initializer.
- `struct us_data` is the central runtime object containing USB device/interface pointers, flags, cached pipes, selected transport/protocol callbacks, SCSI command state, URBs, scatter-gather request, DMA buffer, thread synchronization, scan work, subdriver state, and last-sector workaround state.
- Dynamic flag indices include `US_FLIDX_URB_ACTIVE`, `SG_ACTIVE`, `ABORTING`, `DISCONNECTING`, `RESETTING`, `TIMED_OUT`, `SCAN_PENDING`, `REDO_READ10`, and `READ10_WORKED`.
- Callback typedefs: `trans_cmnd`, `trans_reset`, `proto_cmnd`, `extra_data_destructor`, and `pm_hook`.
- Core APIs: `usb_stor_probe1()`, `usb_stor_probe2()`, `usb_stor_disconnect()`, reset/power callbacks, and `usb_stor_adjust_quirks()`.
- `module_usb_stor_driver()` wraps module init/exit for usb-storage-style drivers.

## Control Flow
The header itself has no runtime flow, but its structure encodes the usb-storage lifecycle: probe fills `struct us_data`, selects protocol/transport callbacks, starts a control thread, queues scan work, handles commands through `us->proto_handler` and `us->transport`, and tears down resources on disconnect.

## Dependencies
- Includes USB, usb-usual quirk definitions, block, completion, mutex, workqueue, and SCSI host headers.
- Depends on SCSI host private data embedding: `us_to_host()` and `host_to_us()` convert between `struct us_data` and `struct Scsi_Host`.

## Integration Points
- `usb.c` provides most declared core APIs and fills `struct us_data` fields.
- `transport.c` consumes `struct us_data` transfer, flag, and reset fields.
- `uas-detect.h` uses `usb_stor_adjust_quirks()` and quirk flags from this core.
- Subdrivers use `extra`, `extra_destructor`, initializer callbacks, and the module helper.

## Risks
- `struct us_data` field semantics are shared across threads, USB callbacks, and SCSI error handling; changing layout or flag meaning has broad impact.
- The `module_usb_stor_driver()` macro hides init/exit behavior and must stay aligned with USB registration expectations.
- `fflags` and `dflags` are distinct: confusing fixed quirks with dynamic state can break recovery.

## Test/Build Signals
- Build signal is broad: any usb-storage translation unit including this header must compile.
- Runtime signals include successful probe, command processing, suspend/resume, reset callbacks, and disconnect cleanup without leaked host references.
