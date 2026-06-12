# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/gpio.h

## Purpose
`gpio.h` defines the generic GPIO wrapper used by display services. It associates a logical GPIO ID/enumeration with a hardware pin, mode, output state, and a union of specialized hardware containers for DDC, generic GPIO, and HPD use.

## Important APIs/data structures
`union gpio_hw_container` can hold `hw_ddc`, `hw_generic`, or `hw_hpd` pointers. `struct gpio` stores the owning GPIO service, hardware pin, GPIO ID, enable/index value, hardware container, current mode, and VBIOS-defined output state.

A larger `struct gpio_funcs` factory/translation interface is present but disabled under `#if 0`. It documents intended operations for creating DDC data/clock, generic, HPD, pad, sync, and GSL pins, plus offset-to-ID and ID-to-offset translation.

## Control flow
Active code treats `struct gpio` as a state container created and managed by GPIO service code elsewhere. Depending on the logical use, the relevant member of `gpio_hw_container` points at DDC, generic, or HPD hardware. Mode and output state guide pin programming.

## Dependencies
The header includes `gpio_types.h`, which supplies GPIO services, pin types, IDs, modes, output states, and hardware pin abstractions.

## Integration points
GPIO objects support link detection, HPD handling, DDC/I2C wiring, panel or board-specific pins, and VBIOS-described GPIO defaults.

## Risks
The union requires callers to know which hardware container is valid for a given GPIO. The disabled function table means lifecycle and translation APIs are defined elsewhere or intentionally excluded; assumptions based on the disabled code would be wrong. VBIOS output-state defaults must be honored safely.

## Test/build signals
Build signals are successful inclusion by GPIO service implementations. Runtime signals include HPD detection, DDC transactions, generic GPIO mode switching, correct VBIOS pin mapping, and no invalid union member use.
