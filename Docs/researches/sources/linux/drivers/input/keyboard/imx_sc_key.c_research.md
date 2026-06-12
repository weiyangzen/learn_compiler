# Research: sources/linux/drivers/input/keyboard/imx_sc_key.c

## Purpose
i.MX System Controller key driver. It listens for SCU wake-button notifications, queries SCU firmware for button state, and reports a firmware-defined keycode.

## Important APIs and Data Structures
`struct imx_key_drv_data` stores keycode, current key state, delayed work, input device, SCU IPC handle, and notifier. `struct imx_sc_msg_key` wraps the RPC header plus returned state. Constants define SCU IRQ group/button and RPC function `IMX_SC_MISC_FUNC_GET_BUTTON_STATUS`.

## Control Flow
Probe obtains the SCU IPC handle, reads required `linux,keycodes`, allocates/registers input, enables the SCU wake IRQ group, installs cleanup, and registers a notifier. The notifier checks button events in the wake group, wakes the parent, and schedules debounce work. The delayed worker sends an SCU RPC, masks the returned state to the low byte, emits changed key state, relaxes PM on release, and reschedules while pressed.

## Dependencies
Depends on NXP SCU firmware IPC/IRQ APIs, platform device binding `fsl,imx-sc-key`, input core, delayed work, and device properties.

## Integration Points
Platform driver `imx-sc-key`. Firmware provides the Linux keycode and SCU notification source. Cleanup disables the SCU IRQ group and unregisters the notifier.

## Risks
SCU RPC failure drops that sample. The driver requires `linux,keycodes` and does not default a key. State semantics depend on SCU returning valid low-byte status despite extra response bytes.

## Test and Build Signals
Build needs SCU firmware support headers. Runtime validation includes notifier registration, key press/release reports after debounce, long-press repeat polling, and cleanup unregistering SCU notifications.
