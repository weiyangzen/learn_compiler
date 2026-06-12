# Research: sources/linux/drivers/input/keyboard/charlieplex_keypad.c

## Purpose
This platform driver scans a GPIO-driven charlieplex keypad without interrupts. It drives one line at a time, reads the remaining lines, debounces a single detected switch code, and reports key events through an input polling device.

## Important APIs/Data Structures
- `struct charlieplex_keypad`: input device, GPIO array, line count, settling time, debounce threshold/count, current code, and candidate debounce code.
- `MATRIX_SCAN_CODE()` and `matrix_keypad_build_keymap()` provide matrix-style key indexing over an `nlines x nlines` logical map.
- `charlieplex_keypad_scan_line()` drives one GPIO high and reads all lines to find the asserted input.

## Control Flow
Probe reads required `poll-interval`, optional `debounce-delay-ms` and `settling-time-us`, initializes all `line` GPIOs as inputs with consumer names, builds a square keymap, enables optional autorepeat, configures MSC_SCAN reporting, sets up input polling, and registers the input device.

On each poll, every line is briefly driven as output and the others are read. The first nonzero scan code becomes the candidate state. `charlieplex_keypad_check_switch_change()` requires the same candidate for enough polls to cross the debounce threshold, then `charlieplex_keypad_report_key()` releases the old code and presses the new code.

## Dependencies
- Platform/OF compatible `gpio-charlieplex-keypad`.
- GPIO descriptor arrays, input polling, matrix-keypad helpers, device properties, and sleepable GPIO reads.

## Integration Points
- Exposes a host-bus input device named after the platform device.
- Uses the standard `linux,keymap` matrix binding shape via matrix-keypad helpers.

## Risks
- Only one detected switch is reported per poll; simultaneous charlieplex key presses are not represented.
- `MATRIX_MAX_ROWS` bounds the line count, and the square keymap includes impossible self-line combinations unless omitted by keymap.
- The code treats negative scan errors by skipping state changes, so persistent GPIO read errors leave the previous key state active.
- Debounce threshold derives from integer division of debounce delay by poll interval; very small values can produce immediate transitions.

## Test/Build Signals
- Build requires GPIO consumer, input polling, platform, and matrix-keypad support.
- Runtime testing should verify each line direction returns to input after scanning, no phantom self-line keys are mapped, debounce releases old keys reliably, and poll interval is nonzero.
