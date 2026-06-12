# Research: sources/linux/drivers/media/rc/ati_remote.c

## Purpose
This USB driver supports ATI/X10-style RF remote receivers and exposes both rc-core scancode input and an optional mouse input device for directional/mouse-button events.

## Important APIs/Data Structures
`struct ati_remote` tracks USB device/interface, interrupt IN/OUT URBs, coherent buffers, endpoint descriptors, rc/input devices, repeat/acceleration state, wait queue, and open-user count. `ati_remote_tbl` maps high scancodes to mouse buttons or relative pointer motion. Receiver types select default rc keymaps for ATI, Medion variants, and SnapStream FireFly.

## Control Flow
Probe validates two interrupt endpoints, allocates rc/input state and URBs, initializes hardware with two output packets, registers the rc device, and optionally registers the mouse device. Opens submit the interrupt IN URB once for the shared rc/input users. IN URB completion validates packet checksum/channel, filters ignored channels, converts mouse-like scancodes to input events or rc-core keydown/keyup events, then resubmits the URB. Disconnect unregisters devices, kills URBs, and frees buffers.

## Dependencies
The file depends on USB core/input helpers, rc-core, input subsystem, wait queues, jiffies timing, and module parameters for channel/repeat/mouse/debug behavior.

## Integration Points
It integrates with rc keymaps through `rc_dev->map_name`, with user-space input through rc-core and optional mouse `input_dev`, and with USB hotplug through the device ID table.

## Risks
Packet filtering and repeat suppression are tuned for hardware quirks; changing timing can regress key repeat behavior. Mouse/scancode split depends on keymap lookup for wheel-like codes. Shared open counting must keep URB lifetime correct across two input devices.

## Test/Build Signals
Build requires `CONFIG_RC_ATI_REMOTE`. Runtime signals include matching supported USB IDs, successful hardware initialization packets, rc device registration, optional mouse registration, and valid input events without checksum warnings.
