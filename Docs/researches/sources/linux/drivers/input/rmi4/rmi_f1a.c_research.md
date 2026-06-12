# Research: sources/linux/drivers/input/rmi4/rmi_f1a.c

## Purpose
Implements Synaptics RMI4 Function 1A as a simple button/key reporting function. It maps firmware button bits to Linux key codes supplied by firmware or device properties.

## Important APIs/Data Structures
`struct f1a_data` holds the shared `input_dev`, a dynamically read keymap, and key count. `rmi_f1a_parse_device_properties()` reads the `linux,keycodes` u32 property. `rmi_f1a_attention()` reads the button bitmask and reports each configured key.

## Control Flow
Probe requires an existing RMI input device from `rmi_driver_data`, allocates `f1a_data`, parses keycodes, registers EV_KEY capabilities, and stores the keycode table in the input device. Config enables the function IRQ only if at least one key is configured. Attention reads one byte from the function data base and reports each mapped key according to the bit position.

## Dependencies
Uses Linux device properties, the input core, and RMI register reads/IRQ-bit callbacks from `rmi_driver.h`. The file assumes the RMI core has already created a shared input device.

## Integration Points
The handler `rmi_f1a_handler` binds RMI function `0x1a`. Device firmware or board description supplies `linux,keycodes`, while the RMI core supplies the shared input device and IRQ routing.

## Risks
Only a one-byte bitmask is read, so keymaps longer than eight entries would not be represented by the current data path. If `linux,keycodes` is absent, probe succeeds but config leaves IRQs disabled and the function is inert. The attention handler does not call `input_sync()` itself, relying on broader input synchronization behavior.

## Test/Build Signals
Build signal is the `rmi_f1a_handler` registration. Test signals include malformed property rejection, no-property no-op behavior, correct EV_KEY capabilities, IRQ enablement only with keys, and key events matching the data-register bitmask.
