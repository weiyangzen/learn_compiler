# Research: sources/linux/drivers/input/rmi4/rmi_f21.c

## Purpose
Implements Synaptics RMI4 Function 21 for ForcePad-style force-click button reporting. It reports a single button, defaulting to `BTN_LEFT`, and marks the shared input device as a buttonpad.

## Important APIs/Data Structures
`struct f21_data` stores the input device, key code, attention-data sizing, direct data-register sizing, and local data buffer. Constants describe sensor/finger count masks, report formats, and the force-click bit. `rmi_f21_attention()` is the main reporting path.

## Control Flow
Probe requires a shared RMI input device, initializes the keycode and input properties, then derives attention and register offsets from F21 query information. Config enables the function IRQ. Attention consumes prefetched attention data when present or reads the computed data-register range, extracts the force-click bit at the computed button offset, and reports the configured key.

## Dependencies
Depends on RMI core register access and IRQ callbacks, the input core, and shared `rmi_driver_data.input`. It uses Linux bit helpers for masks and fixed maximum sizes for local buffers.

## Integration Points
The handler `rmi_f21_handler` binds function `0x21`. It contributes button state to the same input device used by the main touch function and consumes transport-provided attention payloads in the shared `drvdata->attn_data` stream.

## Risks
The probe path appears to test query-format bits against `fn->fd.query_base_addr` rather than query register contents in this snapshot, which is a high-risk source-local build/runtime concern. Offset calculations must remain consistent with transport attention layout or later function handlers can become misaligned. The function reports only one key and does not sync input locally.

## Test/Build Signals
Build signal is `rmi_f21_handler`. Runtime tests should cover old/new report formats, devices with and without finger-count query data, prefetched and direct-read attention paths, and `INPUT_PROP_BUTTONPAD` exposure.
