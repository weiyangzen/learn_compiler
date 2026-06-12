# Research: sources/linux/drivers/input/keyboard/omap-keypad.c

## Purpose
Legacy OMAP1 MPUIO keypad driver. It scans a platform-data-described matrix using OMAP1 I/O registers, with tasklet/timer handling for pressed-key polling.

## Important APIs and Data Structures
`struct omap_kp` stores input, timer, IRQ, row/column counts, scan delay, debounce flag, and flexible keymap. Global `keypad_state`, `kp_tasklet`, `kp_enable`, and `kp_cur_group` track shared controller state. It uses platform data `omap_kp_platform_data`.

## Control Flow
Probe validates platform data, allocates state/input, masks keypad interrupt, sets tasklet data, builds keymap, registers input, enables optional debounce, scans initial state, requests IRQ, and unmasks interrupts. IRQ masks hardware and schedules tasklet. The tasklet scans each column, diffs against global state, reports key changes subject to group filtering, syncs, and either starts a timer while keys remain down or unmasks the interrupt when idle. Sysfs `enable` toggles the IRQ.

## Dependencies
Depends on OMAP1 MPUIO register accessors, platform data keymap, tasklets, timers, input matrix helpers, and sysfs device groups.

## Integration Points
Platform driver `omap-keypad`; exposes sysfs `enable` and an input device named `omap-keypad`.

## Risks
Global tasklet/state restrict practical use to one keypad instance. Group-mask filtering is encoded into key values. Removal must coordinate tasklet disable, hardware mask, IRQ free, timer shutdown, and tasklet kill.

## Test and Build Signals
Test with platform data, IRQ mask/unmask behavior, timer polling while held, sysfs enable toggling, group-filtered key reporting, and clean removal.
