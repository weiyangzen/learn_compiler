# Research: sources/linux/drivers/hid/hid-google-stadiaff.c

## Purpose
`hid-google-stadiaff.c` adds rumble support for Google Stadia controllers over USB and Bluetooth. It installs a memless force-feedback callback and sends the controller's output report asynchronously from a work item.

## Important APIs/data structures
`struct stadiaff_device` stores the HID device, output report, spinlock, removal flag, cached strong/weak magnitudes, and work item. `STADIA_FF_REPORT_ID` selects report ID 5. `stadiaff_init()` validates that the output report has two values with `hid_validate_values()`, sets `FF_RUMBLE`, creates the memless FF device, and initializes state.

## Control flow
Probe parses HID, starts hardware without default FF connection, then initializes Stadia FF. Userspace rumble playback reaches `stadiaff_play()`, which updates magnitudes under spinlock and schedules work unless removal has begun. `stadiaff_work()` copies cached magnitudes to the output report field under spinlock and calls `hid_hw_request()` to set the report. Remove sets `removed`, cancels pending work, and stops HID.

## Dependencies
The file depends on HID core, input force-feedback, workqueues, spinlocks, managed allocation, and `hid-ids.h` for Google Stadia IDs.

## Integration points
The driver registers as `stadia` for both USB and Bluetooth Stadia controller IDs. Its main external surface is the input device's `FF_RUMBLE` capability.

## Risks
The work item dereferences `report->field[0]` based on initialization validation; descriptor changes could break rumble. Removal synchronization relies on the `removed` flag plus `cancel_work_sync()`. Magnitude values are written as full 16-bit values into HID field values, assuming the report descriptor expects that scale.

## Test/build signals
Build requires HID and input FF support. Runtime validation includes probe success, `FF_RUMBLE` capability, output report ID 5 with two fields, rumble over USB and Bluetooth, and no report submission after remove. Failure tests should exercise missing output report, FF creation failure, and rapid play/remove races.
