# Research: sources/linux/drivers/input/mouse/sentelic.c

## Purpose

`sentelic.c` implements the Sentelic Finger Sensing Pad PS/2 protocol. It detects FSP devices, reads/writes private registers through custom PS/2 command sequences, configures relative or absolute/multitouch mode depending on hardware revision, reports input events, and exposes sysfs controls for registers, scrolling, flags, and driver version.

## Important APIs/Data Structures

- Public psmouse hooks: `fsp_detect()` and `fsp_init()`.
- Register access helpers: `fsp_reg_read()`, `fsp_reg_write()`, `fsp_page_reg_read()`, `fsp_page_reg_write()`, and `fsp_reg_write_enable()`.
- Hardware setup helpers: `fsp_activate_protocol()`, `fsp_onpad_vscr()`, `fsp_onpad_hscr()`, `fsp_opc_tag_enable()`, and `fsp_set_input_params()`.
- Runtime packet handler: `fsp_process_byte()`.
- `struct fsp_data` from `sentelic.h` stores version/revision, button mode, flags, scroll state, last sysfs register query, and last multitouch finger.
- Sysfs attributes are grouped in `fsp_attribute_group`.

## Control Flow

Detection reads `FSP_REG_DEVICE_ID` and accepts ID `0x01`. Initialization reads version/revision/serial number, allocates private state, installs packet/reconnect/cleanup callbacks, activates the protocol, configures input capabilities, and creates sysfs attributes. Activation first enters IntelliMouse Explorer-style 4-byte packet mode. Older hardware remains relative and enables on-pad click tags plus vertical/horizontal scroll zones; C0 and newer hardware enables absolute one/two-finger output.

Runtime packet handling waits for 4 bytes. Absolute packets decode 10-bit coordinates, filter finger-up noise, maintain two multitouch slots with firmware workarounds, report absolute axes, touch/tool keys, and buttons. Normal and normal-OPC packets optionally filter on-pad clicks, translate special scroll/button data in byte 3, report wheel/hwheel/back/forward, and then report standard PS/2 packet data. Reconnect re-detects, re-reads version, and reactivates protocol. Disconnect removes sysfs, resets optional features, and frees private state.

## Dependencies

The file depends on input and multitouch APIs, libps2 low-level command helpers, serio, jiffies for optional packet debugging, slab allocation, psmouse core helpers/macros, and `sentelic.h` constants/state.

## Integration Points

`psmouse-base.c` registers `fsp_detect()`/`fsp_init()` as `PSMOUSE_FSP` when `CONFIG_MOUSE_PS2_SENTELIC` is enabled. The file uses psmouse sysfs attribute helpers for device-specific controls and psmouse standard packet reporting for relative mode. It mutates `psmouse->private`, `protocol_handler`, `disconnect`, `reconnect`, `cleanup`, and `pktsize`.

## Risks

Register access uses undocumented multi-byte PS/2 command sequences that intentionally provoke resend/fail responses and must avoid collisions with normal command/sample-rate values. `fsp_reg_read()` deactivates and reactivates the mouse internally, so sysfs and reconnect paths rely on core locking. Old/new hardware behavior diverges significantly; wrong version handling can select poor mode or wrong input capabilities. The packet parser modifies packet bytes in place for filtering and scroll translation, which affects standard reporting. Some sysfs setters ignore helper return values after calling scroll toggles.

## Test/Build Signals

Build depends on `CONFIG_MOUSE_PS2_SENTELIC`, input MT support, and libps2. Runtime signals include version log messages, sysfs attribute creation errors, register read/write debug logs, inability to enable 4-byte packet format, and setup failures for SYSCTL/OPC/absolute output. Validation should cover older relative devices, C0+ absolute multitouch devices, sysfs register/page access, vertical/horizontal scroll toggles, on-pad click filtering, reconnect, and cleanup reset behavior.
