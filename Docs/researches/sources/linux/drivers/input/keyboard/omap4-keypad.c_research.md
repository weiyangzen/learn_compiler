# Research: sources/linux/drivers/input/keyboard/omap4-keypad.c

## Purpose
OMAP4/OMAP5 keypad controller driver. It reads full-code matrix registers, reports changed keys, and uses runtime PM to handle controller idle and key-up errata.

## Important APIs and Data Structures
`struct omap4_keypad` stores input, MMIO base, IRQ, scan mutex, matrix dimensions, revision-dependent register offsets, row shift, autorepeat flag, current 64-bit key state, keymap, and functional clock. Register macros cover OMAP4 keypad control, interrupt, debounce, wake, state machine, and full-code registers.

## Control Flow
Probe gets IRQ/clock, parses matrix properties, maps registers, enables runtime PM to read revision, stops hardware, allocates input/keymap, requests threaded IRQ, registers input, and sets wake IRQ. Open resumes runtime PM, enables clock, programs control/debounce/interrupt/wakeup registers, and enables IRQ. Top-half IRQ checks status; thread resumes device, reads low/high full-code registers, scans changed keys, clears IRQ status, and autosuspends. Runtime suspend checks the state machine; if idle, it scans all keys up to work around missed key-up events.

## Dependencies
Depends on platform resources, clock framework, runtime PM/autosuspend, wake IRQ helpers, OF matrix properties, matrix keypad helpers, and threaded IRQs.

## Integration Points
Platform driver `omap4-keypad`, compatible `ti,omap4-keypad`. The input open/close lifecycle actively starts and stops hardware scanning.

## Risks
Revision offsets must match hardware. Errata workaround depends on runtime suspend timing. Full-code bit interpretation assumes rows are encoded in 8-bit groups.

## Test and Build Signals
Validate revision detection, runtime PM transitions, IRQ thread key scanning, key-up recovery after idle, wake IRQ setup, and `linux,input-no-autorepeat` behavior.
