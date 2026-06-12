# Research: sources/linux/drivers/platform/x86/asus-tf103c-dock.c

## Purpose

`asus-tf103c-dock.c` is a device-specific I2C driver for the ASUS TF103C keyboard dock. The dock exposes an embedded controller plus keyboard, touchpad, interrupt, and USB-enable functions across multiple I2C addresses, so the driver creates child I2C clients, reconstructs keyboard HID reports, forwards touchpad interrupts, and controls dock power based on the dock hot-plug GPIO.

## Important APIs and Data Structures

- `struct tf103c_dock_data` is the central state container. It owns delayed HPD work, EC/interrupt/keyboard/touchpad I2C clients, GPIO descriptors, IRQ numbers, a synthetic top-row `input_dev`, a synthetic HID keyboard, a nested touchpad IRQ domain, board revision, fn-key tracking state, and the keyboard report buffer.
- `tf103c_dock_gpios` provides hardcoded GPIO mappings for the TF103C ACPI/I2C device, including dock power, dock IRQ, hot-plug detect, and board revision.
- `tf103c_dock_kbd_hid_desc` is a reconstructed HID descriptor for the keyboard boot report, used by a custom `hid_ll_driver`.
- `tf103c_dock_toprow_codes` maps the dock top row to multimedia/system keys or F1-F12/SysRq depending on `fnlock` and AltGr state.
- EC command arrays (`tf103c_dock_enable_cmd`, `tf103c_dock_usb_enable_cmd`, `tf103c_dock_suspend_cmd`) encode fixed 9-byte control payloads written to the dock EC.

## Control Flow

Probe first rejects non-TF103C systems through DMI because the GPIO lookup table is board-specific. It allocates driver state, installs the GPIO lookup table with cleanup, reads board revision, configures dock power, obtains the dock IRQ and HPD IRQ, creates extra I2C clients at the interrupt and keyboard addresses, registers a synthetic input device for top-row keys, registers a synthetic HID keyboard, creates a one-entry IRQ domain for the touchpad interrupt, and starts HPD monitoring.

Hot-plug detect is edge-triggered and debounced through `hpd_work`. When HPD is asserted, `tf103c_dock_enable()` powers the dock on for revision 1 boards, waits 500 ms, then enables the EC interrupt. When HPD is deasserted, `tf103c_dock_disable()` disables the IRQ, unregisters the touchpad client, and powers the dock down when applicable.

The dock interrupt handler reads the interrupt packet from the interrupt I2C client. Out-of-band report IDs dispatch either nested touchpad IRQ handling or keyboard processing. SCI values synthesize some top-row key events. SMI values perform EC wake handling, USB enablement, keyboard enablement, and dynamic touchpad client creation.

Keyboard data is read through a repeated-start I2C transaction that writes a 16-bit data register address and reads up to 11 bytes. Report ID `0x11` is filtered for AltGr/Fn-lock behavior and forwarded to HID if the HID device is open. Report IDs `0x13` and `0x14`, plus some SCI events, are converted into top-row input events with explicit press/release tracking.

Suspend stops HPD work and, if docked, writes a suspend command and optionally enables wake on the dock IRQ. Resume disables wake if needed, re-enables the EC when the dock is still present, and restarts HPD.

## Dependencies

The driver depends on Linux I2C, ACPI matching, DMI matching, GPIO lookup/consumer APIs, input, HID, IRQ domains, nested IRQ handling, workqueues, and PM helpers. It also depends on the ELAN I2C touchpad driver by creating an `"elan_i2c"` child device with an `elan,clickpad` software-node property.

## Integration Points

- ACPI binding is through the `NPCE69A` I2C device ID.
- DMI restricts operation to `ASUSTeK COMPUTER INC.` product `TF103C`.
- The synthetic HID device integrates the keyboard with the HID/input stack.
- The top-row input device exposes special keys and Fn-modified function keys separately from the HID keyboard stream.
- The touchpad is integrated by registering an I2C child device and feeding it a nested IRQ from the dock EC.
- Wakeup integration is through `device_init_wakeup()` and IRQ wake handling.

## Risks

- GPIO mappings are hardcoded for one board family; accidental binding on other systems would manipulate unrelated GPIOs, which is why DMI gating is essential.
- EC and keyboard packet formats are reverse-engineered. Unknown packet sizes or report IDs are warned about and ignored, so firmware variants may lose input functionality.
- Power sequencing relies on a fixed 500 ms sleep and board-revision-specific behavior; incorrect revision handling could leave the dock unpowered or always powered.
- The touchpad client is created dynamically on an SMI status event and re-probed after resume, so ordering bugs could affect touchpad availability.
- Fn-lock and AltGr filtering deliberately rewrites the keyboard report buffer before HID forwarding, which is necessary for the dock but sensitive to HID report layout changes.

## Test and Build Signals

- Build coverage should include `CONFIG_I2C`, `CONFIG_HID`, `CONFIG_INPUT`, GPIO, IRQ domain, ACPI, and PM paths.
- Runtime validation needs real TF103C hardware: dock insertion/removal, keyboard HID input, top-row multimedia/F-key switching, AltGr+Esc fn-lock toggling, touchpad IRQ delivery, USB enablement, suspend/resume, and wake from dock IRQ.
- Logs to inspect include warnings for unknown keyboard data, unknown interrupt data, unknown SCI/SMI values, child I2C registration failures, and HID registration failures.
- The source includes a missing closing angle bracket in `MODULE_AUTHOR("Hans de Goede <hdegoede@redhat.com")` as written, so a syntax build check is an important signal for this snapshot.
