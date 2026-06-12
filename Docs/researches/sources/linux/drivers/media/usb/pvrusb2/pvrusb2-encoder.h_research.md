# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-encoder.h

## Purpose
Declares the PVRUSB2 CX23416 encoder control API.

## Important APIs/Data Structures
- Forward declares `struct pvr2_hdw`.
- Declares `pvr2_encoder_adjust()`, `pvr2_encoder_configure()`, `pvr2_encoder_start()`, and `pvr2_encoder_stop()`.

## Control Flow
No executable logic. The order implied by callers is configure/adjust before stream start and stop on stream teardown.

## Dependencies
No direct includes beyond the guard and forward declaration, keeping the interface narrow.

## Integration Points
Included by hardware state-machine code that manages encoder firmware and analog streaming.

## Risks
The API does not encode state preconditions, so callers must ensure firmware is loaded, hardware fields are initialized, and locking is appropriate before invoking it.

## Test/Build Signals
Compiler checks validate signatures; runtime tests should observe successful configure/start/stop transitions through the hardware streaming path.
