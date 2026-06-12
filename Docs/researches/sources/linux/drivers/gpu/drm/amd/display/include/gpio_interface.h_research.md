# Research: sources/linux/drivers/gpu/drm/amd/display/include/gpio_interface.h

## Purpose
Declares the public handle-level GPIO interface used by AMD display code after a GPIO object has been created. It abstracts pin mode, values, locking, configuration, and typed access to DDC/HPD/generic GPIO backends.

## Important APIs/data structures
The file forward-declares `struct gpio` and exposes `dal_gpio_open`, `dal_gpio_open_ex`, `dal_gpio_close`, value get/set, mode queries and changes, pin lock/unlock, ID/enum accessors, config and pin info accessors, sync/output-state queries, and downcasts to `struct hw_ddc`, `struct hw_hpd`, and `struct hw_generic`.

## Control flow
Expected lifecycle is create a GPIO through the service layer, open it in a `gpio_mode`, optionally set config or read/write value, then close and destroy through the matching owner. Lock/unlock calls bracket exclusive pin access.

## Dependencies
Includes `gpio_types.h` for result, mode, config, ID, and pin metadata, and `grph_object_defs.h` for sync source definitions.

## Integration points
Used by DDC, HPD interrupt, generic mux, sync, and board-specific pin control code. Higher layers should not directly manipulate register offsets once a `struct gpio` handle exists.

## Risks
This is only a contract header; misuse risks come from invalid mode transitions, setting values on input pins, or failing to close/lock/unlock consistently. The typed backend getters expose implementation-specific handles, so callers must know the GPIO kind.

## Test/build signals
Build failures surface as missing `struct gpio` implementation or mismatched enum types. Runtime signals include correct return codes for null handles, busy devices, repeated opens, mode changes, and read/write operations across DDC, HPD, and generic pins.
