# Research: sources/linux/drivers/input/rmi4/rmi_f03.c

## Purpose
Implements Synaptics RMI4 Function 03, a PS/2 pass-through function that exposes an embedded PS/2 guest device through the Linux serio layer. It lets upper input drivers talk to the guest via a `SERIO_PS_PSTHRU` port and forwards RMI attention data as serio bytes.

## Important APIs/Data Structures
`struct f03_data` stores the owning `rmi_function`, the allocated `serio` port, registration state, overwritten mouse-button bits, device count, and receive queue length. The public helpers `rmi_f03_overwrite_button()` and `rmi_f03_commit_buttons()` let GPIO/button functions inject out-of-band button state into the PS/2 stream. The function handler is `rmi_f03_handler` for RMI function `0x03`.

## Control Flow
Probe allocates `f03_data`, reads query registers in `rmi_f03_initialize()`, and records device count and queue length. Config registers the serio pass-through port once, or re-enables function IRQs on later configuration. `rmi_f03_pt_open()` drains stale output-buffer data before enabling IRQ bits, while `rmi_f03_pt_close()` clears them. Attention handling consumes transport-provided attention bytes when present, otherwise reads F03 data registers, decodes timeout/parity flags, and calls `serio_interrupt()`.

## Dependencies
Depends on RMI core helpers (`rmi_read`, `rmi_read_block`, `rmi_write`, IRQ-bit callbacks, `rmi_driver_data`) and the serio core (`serio_register_port`, `serio_interrupt`, `SERIO_OOB_DATA`). It includes `rmi_driver.h` for function and driver integration.

## Integration Points
The registered serio port is parented under the RMI function device and is visible to PS/2 consumers. F30/F3A can find F03 and use the exported overwrite/commit helpers to map trackstick physical buttons into the pass-through mouse stream. Transport drivers can deliver pre-fetched attention payloads through `drvdata->attn_data`.

## Risks
The receive queue length controls stack buffer use and attention payload consumption, so incorrect query parsing can desynchronize later function handlers. Missing or short transport attention data is only warned and consumed conservatively. The out-of-band button path assumes the serio driver is paused and present before calling driver interrupts directly.

## Test/Build Signals
The source declares `MODULE_LICENSE("GPL")` and an RMI function handler named `rmi_f03_handler`. Useful runtime signals are successful serio registration, PS/2 guest probing through the serio stack, correct byte forwarding with timeout/parity flags, and IRQ enable/disable behavior across open, close, and reconfiguration.
