# Research: sources/linux/drivers/input/rmi4/rmi_f3a.c

## Purpose
Implements Synaptics RMI4 Function 3A for GPIO-backed button reporting. It maps valid input GPIOs to Linux button codes or to F03 PS/2 pass-through button overrides for trackstick configurations.

## Important APIs/Data Structures
`struct f3a_data` stores GPIO count, register count, data registers, GPIO-to-key map, shared input device, optional F03 function pointer, and trackstick state. Key functions are `rmi_f3a_initialize()`, `rmi_f3a_map_gpios()`, `rmi_f3a_attention()`, and `rmi_f3a_report_button()`.

## Control Flow
Probe requires a shared input device, reads the general query byte to determine GPIO count, reads query1 for GPIO existence and control1 for direction, maps valid input GPIOs to buttons, and stores driver data. Config optionally locates F03 for trackstick buttons and enables IRQs. Attention reads GPIO data from transport attention payload or data registers, reports each mapped button, and commits F03 out-of-band button state when needed.

## Dependencies
Depends on RMI core I/O, input core, platform GPIO policy from `rmi_device_platform_data.gpio_data`, and F03 helpers for trackstick button forwarding.

## Integration Points
The handler `rmi_f3a_handler` binds function `0x3a`. It contributes key mappings to the shared RMI input device and can set `INPUT_PROP_BUTTONPAD`. It links to F03 dynamically during config with `rmi_find_function()`.

## Risks
The GPIO key map allocation is capped by the trackstick range while `keycodemax` is set to full GPIO count, so consumers must avoid unmapped indexes. Button polarity is inverted from data bits, which must match hardware. Trackstick integration silently falls back to normal reporting if F03 is unavailable.

## Test/Build Signals
Build signal is `rmi_f3a_handler`. Runtime tests should cover valid/invalid GPIO direction mapping, buttonpad behavior, transport attention consumption, direct register reads, and F03 commit behavior for trackstick GPIOs.
