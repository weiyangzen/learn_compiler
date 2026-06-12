# Research: sources/linux/drivers/tty/vt/keyboard.c

## Purpose

`keyboard.c` is the virtual terminal keyboard input implementation. It connects Linux input devices to the active virtual console, translates keycodes through kernel keymaps, handles keyboard modes, dead keys, Unicode input, braille chords, LED state, function strings, and keyboard-related VT ioctls.

The file also exports notifier registration so other kernel components can observe or intercept keyboard events.

## Important APIs and Data Structures

- `kbd_table[MAX_NR_CONSOLES]`: per-console `struct kbd_struct` state for keyboard mode, locks, LED flags, and sticky modifier state.
- `key_down`, `shift_down`, `shift_state`: global physical key and modifier state tracked under `kbd_event_lock`.
- `k_handler[]`: key symbol type dispatch table for `KT_LATIN`, `KT_FN`, `KT_SPEC`, `KT_PAD`, `KT_SHIFT`, `KT_BRL`, `KT_CSI`, and related types.
- `fn_handler[]`: special function-key dispatch for enter, caps lock, console switching, scrollback, SAK, spawn console, and diagnostics.
- `keyboard_notifier_list`: atomic notifier chain exported by `register_keyboard_notifier()` and `unregister_keyboard_notifier()`.
- `vt_spawn_con`: exported spawn-console signal target protected by its own spinlock.
- `func_buf_lock`: protects dynamic function-key string storage.
- `kbd_event_lock`: protects key event translation state, keymaps, accent table access, and keyboard mode mutations.
- Public or cross-file APIs include `kbd_init()`, `kd_mksound()`, `kbd_rate()`, `vt_do_diacrit()`, `vt_do_kdskbmode()`, `vt_do_kdskbmeta()`, `vt_do_kbkeycode_ioctl()`, `vt_do_kdsk_ioctl()`, `vt_do_kdgkb_ioctl()`, `vt_do_kdskled()`, `vt_get_leds()`, `vt_set_led_state()`, `vt_kbd_con_start()`, `vt_kbd_con_stop()`, `vt_reset_unicode()`, `vt_get_shift_state()`, `vt_reset_keyboard()`, and keyboard mode bit helpers.

## Control Flow

The input subsystem calls the file's `input_handler` callbacks. Device matching accepts keyboard-like devices with key bits, braille dot keys, or sound capability. Connected devices are opened through the handler and feed events to `kbd_event()`.

`kbd_event()` runs with interrupts disabled and takes `kbd_event_lock`. Raw MSC events from hardware-raw keyboards may be passed to `kbd_rawcode()`. EV_KEY events call `kbd_keycode()`, then the keyboard LED tasklet is scheduled and the console callback is requested to poke blanking state.

`kbd_keycode()` is the central path. It selects the foreground console, sets `kbd`, handles raw and medium-raw keyboard modes, updates `key_down`, filters repeats under some flow-control conditions, computes the effective keymap from shift/lock state, calls keyboard notifiers, resolves keysyms, and dispatches either Unicode output or a typed handler from `k_handler[]`. Post-key notifier events and sticky-lock cleanup happen after handler dispatch.

Character output flows through `put_queue()`, `puts_queue()`, `to_utf8()`, and `put_queue_utf8()` into the console tty flip buffer. Dead keys are tracked in `diacr` and combined by `handle_diacr()` using `accent_table`; Unicode dead-key handling supports multiple dead marks and braille-row composition.

LED state changes are deferred through `keyboard_tasklet` and `kbd_bh()`. The tasklet computes visible LED state, combines lock state where needed, and propagates changes to input devices. Console start/stop helpers update Scroll Lock behavior for tty flow control.

The ioctl helpers copy user data outside locks where practical, validate permissions and sizes, then mutate keymaps, function strings, LED flags, diacritical tables, keycodes, keyboard mode, or meta behavior under the relevant lock.

## Dependencies

- Linux input subsystem: `struct input_handler`, `input_handle`, keycode maps, repeat/rate control, `input_get_keycode()`, `input_set_keycode()`, and sound events.
- TTY layer: flip buffers, tty flow control, line discipline interaction through the console port.
- VT core: `vc_cons`, `fg_console`, console switching, scrollback, console allocation checks, and blanking callback scheduling.
- Console maps: `conv_8bit_to_uni()`, `conv_uni_to_8bit()`, keymap arrays, accent tables, and function-key string tables.
- Capability and uaccess APIs for ioctl permission and user memory handling.
- Architecture-specific raw-keyboard support for PC-like raw scancode emulation.

## Integration Points

- `vt.c` calls keyboard reset/mode helpers while processing terminal modes and console lifecycle events.
- `vt_ioctl.c` routes keyboard ioctls to the `vt_do_*` helpers in this file.
- `selection.c` uses `vt_do_kdgkbmode()` to decide whether selection should store UTF-8.
- Input devices matched by `kbd_handler` feed all keyboard events into the active VT.
- LED triggers and input LED propagation connect console lock state to hardware LEDs.
- Notifier clients can stop key processing or observe keycode, Unicode, keysym, and post-keysym events.

## Risks

- `kbd` is a global pointer rebound to the foreground console in hot paths. Correct locking and foreground-console assumptions are critical.
- Key event state is partly global rather than per-device, so multi-keyboard behavior depends on shared `key_down` and `shift_state`.
- Raw/medium-raw modes must preserve legacy userspace behavior while still allowing SAK in raw mode.
- Ioctl paths touch shared keymaps and function strings; partial allocation or permission mistakes can corrupt user-visible keyboard state.
- Dead-key and Unicode paths combine legacy 8-bit conversion, Unicode values, and braille rows, which makes regressions easy around non-ASCII input.
- Some comments note locking concerns, especially around LED scheduling and callers from VT code.
- Function-key string updates use dynamic storage and a bitmap of kmalloc-backed slots; lifetime mistakes would be visible as leaks or stale pointers.

## Test and Build Signals

- Build signal: kernel compilation of `drivers/tty/vt/keyboard.o` with relevant architecture and input options.
- Functional signals include `loadkeys`, `dumpkeys`, `setleds`, `kbd_mode`, keycode get/set ioctls, Alt-numpad input, dead-key composition, Unicode keyboard mode, VT switching shortcuts, Scroll Lock flow control, and SAK.
- Raw and medium-raw mode behavior should be checked with programs that open console ttys directly.
- Braille chord behavior depends on `brl_timeout` and `brl_nbchords` module parameters.
- Regression-sensitive paths include modifier-aware cursor/CSI keys, CapsLock/Shift interaction, console switching while keys are held, and LED state after VT switches.
