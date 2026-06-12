# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_translate.h

## Purpose
Defines the GPIO hardware translation interface used to convert between register-level GPIO information and logical Display Core GPIO identifiers.

## Important APIs and Data Structures
- `struct hw_translate_funcs` provides `offset_to_id()` and `id_to_offset()` callbacks.
- `struct hw_translate` stores the active function table.
- `dal_hw_translate_init()` selects and initializes a generation-specific function table.

## Control Flow
No executable control flow is present in the header. It defines the interface that `hw_translate.c` initializes and callers use through callback dispatch.

## Dependencies
The header relies on `enum gpio_id`, `struct gpio_pin_info`, `enum dce_version`, and `enum dce_environment` from GPIO/display type headers included by consumers.

## Integration Points
Version-specific translator modules implement this interface. Higher-level GPIO code can remain independent of ASIC register offsets by calling the selected callbacks.

## Risks
Callback implementations must agree on offset, mask, and instance semantics. Since `struct hw_translate` holds only a function pointer table, missing initialization leaves callers with null callbacks.

## Test and Build Signals
Compile-time signals include successful callback type matching in each version-specific translator. Runtime validation is correct round-trip mapping from ID/enumeration to register info and back for supported GPIO pins.
