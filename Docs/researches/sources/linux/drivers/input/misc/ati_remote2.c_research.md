# Research: sources/linux/drivers/input/misc/ati_remote2.c

## Purpose
This file implements the ATI/Philips Remote Wonder II USB RF remote input driver. It claims the device's two USB interfaces, reads separate interrupt streams for mouse motion and key data, filters by remote channel and mode, supports remappable keycodes, and exposes channel/mode masks through module parameters and sysfs.

## Important APIs and Data Structures
`struct ati_remote2` stores the input device, USB device, two interfaces, endpoints, URBs, DMA buffers, repeat timing state, current mode, device name/path, per-mode keycode tables, open/suspend flags, and active channel/mode masks.

`ati_remote2_key_table` maps hardware key bytes to default Linux keycodes. The five modes (`AUX1` through `PC`) have independent keymaps, with the shared mode-key scancode remapped to `KEY_PROG1` through `KEY_PC`.

Important APIs include input open/close, `getkeycode`/`setkeycode`, sysfs attributes `channel_mask` and `mode_mask`, USB probe/disconnect, suspend/resume/reset hooks, and URB completion handlers for mouse and key streams.

## Control Flow
Probe only handles interface 0, verifies endpoint availability, locates and claims interface 1, allocates two coherent buffers and two interrupt URBs, initializes channel/mode masks, sends a vendor control message to configure the receiver channel, creates the input device, and enables remote wakeup.

Opening the input device autoresumes interface 0, submits both URBs unless suspended, and marks the device opened. Mouse URB completion filters by channel/mode and reports `REL_X`/`REL_Y`. Key URB completion filters by channel/mode, decodes press/release/repeat states, applies repeat delay/period, and reports EV_KEY events.

Suspend kills URBs if open and sets a suspended flag. Resume and reset-resume restart URBs if needed, with reset-resume also reprogramming the channel. Disconnect unregisters input, frees URBs/buffers, releases interface 1, and frees state.

## Dependencies
The driver depends on USB input helpers, coherent USB DMA buffers, input keymap APIs, module parameters, sysfs device attributes, USB autosuspend, and global mutex synchronization.

## Integration Points
It matches USB vendor/product `0471:0602`. Userspace sees an input device with keyboard, mouse-button, relative-motion, and repeat capabilities. Runtime configuration is available through module parameters and sysfs `channel_mask`/`mode_mask`; keymaps are remappable via standard input keymap APIs.

## Risks
The driver assumes a two-interface layout and one interrupt endpoint per interface. Channel/mode filtering happens after packets are received, except receiver channel programming can narrow a single-channel mask in hardware. The mode-key filtering workaround depends on `ar2->mode` tracking and could suppress legitimate repeated mode-key-like packets. `setkeycode()` updates key bits without checking for invalid keycodes beyond input core expectations.

## Test and Build Signals
Build requires USB and input. Runtime tests should verify probe with two claimed interfaces, channel setup control message, open/close URB lifecycle, mouse motion reporting, key press/release/repeat behavior, keymap get/set by index and scancode, sysfs mask changes, suspend/resume and reset-resume behavior, and disconnect cleanup without URB use-after-free.
