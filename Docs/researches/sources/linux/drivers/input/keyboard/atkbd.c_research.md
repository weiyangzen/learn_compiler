# Research: sources/linux/drivers/input/keyboard/atkbd.c

## Purpose
This is the generic AT/PS/2 keyboard driver. It binds serio i8042/translated/PS2 serial ports, probes keyboard identity and scancode set support, translates PS/2 byte streams into Linux input events, manages LEDs/repeat rate, exposes runtime sysfs controls, and applies DMI/platform quirks for broken firmware/keyboards.

## Important APIs/Data Structures
- `struct atkbd`: per-keyboard state containing `ps2dev`, input device, name/phys strings, keyboard ID, keycode table, force-release bitmap, scancode set flags, translated/raw mode flags, interrupt parser state, deferred event work, mutex, and Vivaldi function-row metadata.
- `atkbd_set2_keycode`, `atkbd_set3_keycode`, `atkbd_unxlate_table`, and `atkbd_scroll_keys`: key translation tables for set 2, set 3, translated controllers, and optional scroll emulation.
- PS/2 command constants such as `ATKBD_CMD_GETID`, `ATKBD_CMD_SETLEDS`, `ATKBD_CMD_SETREP`, `ATKBD_CMD_SSCANSET`, and response constants such as `ATKBD_RET_ACK`, `ATKBD_RET_RELEASE`, and `ATKBD_RET_EMUL0`.
- Sysfs attributes `extra`, `force_release`, `scroll`, `set`, `softrepeat`, `softraw`, `err_count`, and optionally `function_row_physmap`.

## Control Flow
`atkbd_init()` checks DMI quirks and registers `atkbd_drv`. `atkbd_connect()` allocates state/input device, initializes `ps2dev` with pre-receive and receive callbacks, opens the serio port, probes keyboard ID when writes are possible, chooses set 2 or set 3, resets LED/repeat state, parses firmware keymap/function-row properties, builds key tables and input capabilities, enables receive processing, activates the keyboard, and registers the input device.

Incoming bytes enter through `ps2_interrupt` into `atkbd_pre_receive_byte()` and `atkbd_receive_byte()`. The receive path handles frame/parity resend on non-x86, translated-controller release-bit extraction, emulation prefixes, release prefixes, BAT/reset reconnects, ACK/NAK warnings, rollover errors, scancode compatibility encoding, key lookup, special scroll codes, forced releases, raw/scan MSC events, repeat suppression, and final input synchronization.

LED and repeat changes from the input core are scheduled through delayed work because PS/2 commands may not be safe in interrupt context. Sysfs writes temporarily disable receive processing, may allocate/register a replacement input device when capabilities change, and then re-enable the parser.

## Dependencies
- Linux serio and libps2 infrastructure, input core, workqueues, mutexes, DMI, firmware property APIs, and optional Vivaldi function-row helpers.
- Local `hpps2atkbd.h` supplies additional set-2 scancodes.
- Platform-specific quirks are selected from DMI tables and optional firmware `linux,keymap` and `function-row-physmap` properties.

## Integration Points
- Registers a `serio_driver` named `atkbd` for `SERIO_8042`, `SERIO_8042_XL`, and `SERIO_RS232`/`SERIO_PS2SER`.
- Exposes a Linux input device with EV_KEY, EV_REP, EV_MSC, optional EV_LED, and optional EV_REL scroll-wheel emulation.
- Participates in reconnect/resume via serio `reconnect`, cleanup via `cleanup`, and raw PS/2 command I/O through `ps2_command()`.

## Risks
- The byte parser has many mode-dependent states (`translated`, `emul`, `release`, `xl_bit`); regressions can cause stuck keys, lost releases, or spurious ACK/NAK handling.
- Sysfs changes replace input devices at runtime, so error rollback and synchronization with event work are important.
- DMI forced-release and deactivate quirks are narrow and can affect real hardware behavior.
- Firmware keymaps must fit `ATKBD_KEYMAP_SIZE`; invalid entries abort parsing.

## Test/Build Signals
- Build should cover serio, libps2, input, DMI, and Vivaldi headers.
- Runtime signals include successful serio bind, correct set selection, `/sys` attributes under the serio device, LED/repeat command success, reconnect after BAT/resume, no unexpected `Unknown key` warnings for known hardware, and correct forced-release behavior on listed DMI systems.
