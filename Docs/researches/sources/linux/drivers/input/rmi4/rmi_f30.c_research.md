# Research: sources/linux/drivers/input/rmi4/rmi_f30.c

## Purpose
Implements Synaptics RMI4 Function 30 for GPIO/LED/haptic/mechanical-button capability discovery and GPIO-backed button reporting. It maps valid GPIO inputs into Linux button events or, for trackstick buttons, into F03 PS/2 pass-through out-of-band button state.

## Important APIs/Data Structures
`struct f30_data` stores query capability flags, GPIO/LED count, control-register block descriptors, raw control/data buffers, input mapping, shared input device, and optional F03 link. `struct rmi_f30_ctrl_data` records each control block address, length, and buffer pointer. Important functions include `rmi_f30_initialize()`, `rmi_f30_map_gpios()`, `rmi_f30_attention()`, and `rmi_f30_config()`.

## Control Flow
Probe exits early if platform GPIO data disables F30, then requires the shared input device, reads two query bytes, computes register/control layout based on feature flags, reads control parameters, and maps input GPIOs to button codes. Config refreshes the F03 link for trackstick mode, either disables IRQs or writes saved controls and enables IRQs. Attention reads GPIO data from transport attention data or direct registers, reports mapped buttons, and commits F03 out-of-band buttons when trackstick mode is active.

## Dependencies
Depends on RMI core I/O and IRQ callbacks, Linux input APIs, `rmi_device_platform_data.gpio_data`, and F03 helper functions for trackstick integration.

## Integration Points
The handler `rmi_f30_handler` binds function `0x30`. It contributes key capabilities to the shared input device, can set `INPUT_PROP_BUTTONPAD`, and uses `rmi_find_function(..., 0x03)` to integrate with PS/2 pass-through buttons.

## Risks
Control block layout is highly conditional; a missed feature flag changes later block offsets. The GPIO map allocates only up to the trackstick range but sets `keycodemax` to the full GPIO/LED count, so consumers must not index beyond allocated mappings. Trackstick mode depends on F03 being present during config.

## Test/Build Signals
Build signal is `rmi_f30_handler`. Runtime signals include successful control-register read/write, correct IRQ disable when platform data requests it, mapped GPIO button events, buttonpad property behavior, and F03 out-of-band integration for GPIOs 3 through 5.
