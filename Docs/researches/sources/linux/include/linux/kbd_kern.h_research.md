# Research: sources/linux/include/linux/kbd_kern.h

## Purpose
`kbd_kern.h` declares kernel-internal virtual console keyboard state, flags, and helper operations.

## Important APIs and Data Structures
The key structure is `struct kbd_struct`, containing lock states, sticky lock states, LED mode/state, keyboard mode, and mode flags. It declares `func_table`, `kbd_init()`, LED and console switching helpers, `kbd_ledfunc`, `vt_set_leds_compute_shiftstate()`, and `keymap_count`. Inline helpers get/set/clear/toggle keyboard mode, LED, lock, and sticky-lock bits.

## Control Flow
Keyboard event handling updates `kbd_struct` fields through bit helpers, translates keycodes according to `kbdmode`, and updates LEDs according to `ledmode` and `ledflagstate`. Console callback scheduling and LED computation are external control paths declared here.

## Dependencies
The header depends on tty, interrupt, and keyboard definitions, including key modifier constants and `MAX_NR_FUNC`.

## Integration Points
Virtual terminal, console switching, keyboard input, keymap, and LED ioctl code share this state. The comment notes that externally visible LED order must match internal order used by `KDGETLED`/`KDSETLED`.

## Risks
Bitfield widths limit stored modes and flags. Changing LED or lock ordering can break ioctl semantics. Helpers do not validate flag indexes, so callers must pass defined constants.

## Test/Build Signals
Build signals come from VT keyboard and console code. Runtime signals include keymap loading, modifier locks, LED ioctl behavior, Unicode/raw keyboard modes, and console switch handling.
