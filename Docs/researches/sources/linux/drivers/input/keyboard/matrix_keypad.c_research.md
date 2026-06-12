# Research: sources/linux/drivers/input/keyboard/matrix_keypad.c

## Purpose
Generic GPIO-driven matrix keypad driver. It scans row/column GPIOs after row interrupts, reports changed matrix keys, and supports wakeup from row IRQs.

## Important APIs and Data Structures
`struct matrix_keypad` stores input, row shift, timing options, GPIO descriptors, row IRQs, wakeup bitmap, last column states, delayed work, spinlock, and scan/stopped flags. It uses gpiod consumer APIs, `matrix_keypad_build_keymap()`, and input polling-style delayed work.

## Control Flow
Probe reads timing and inactive-column properties, obtains row/column GPIOs, normalizes active-low polarity, converts rows to IRQs, builds keymap, registers input, and configures wakeup. Input open schedules an immediate scan. Row IRQs disable all row IRQs and schedule delayed scan after debounce. The scan deactivates columns, reads rows one asserted column at a time, emits changed events, reactivates columns, re-enables row IRQs, and reschedules if row state changed during scanning. Close stops work and disables row IRQs.

## Dependencies
Depends on GPIO descriptor APIs, IRQ support, platform device properties, matrix keypad bindings, delayed work, spinlocks, and PM sleep callbacks.

## Integration Points
Platform driver `matrix-keypad`, OF compatible `gpio-matrix-keypad`. Common integration point for boards that wire key matrices directly to GPIOs.

## Risks
Electrical behavior depends on `drive-inactive-cols`, active-low handling, and delay properties. IRQ disabling/enabling must stay balanced across scan races. Large matrices are bounded by matrix helper constants.

## Test and Build Signals
Test with GPIO/IRQ acquisition, immediate open scan, debounce behavior, changed `MSC_SCAN` events, wakeup-source suspend/resume, and active-low board configurations.
