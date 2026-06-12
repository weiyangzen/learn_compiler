# Research: sources/linux/drivers/pwm/core.c

## Purpose
`core.c` implements the generic Linux PWM framework. It manages PWM chips and devices, applies legacy state and newer waveform APIs, provides firmware lookup, sysfs export, a character device ABI, optional GPIO bridging, debugfs reporting, and registration helpers for low-level PWM drivers.

## Important APIs/Data Structures
- Global `pwm_chips` IDR and `pwm_lock` track registered chips.
- `struct pwm_chip`, `struct pwm_device`, `struct pwm_state`, and `struct pwm_waveform` are the central abstractions.
- Exported consumer APIs include `pwm_apply_might_sleep()`, `pwm_apply_atomic()`, `pwm_get_state_hw()`, `pwm_adjust_config()`, `pwm_get()`, `devm_pwm_get()`, `devm_fwnode_pwm_get()`, and `pwm_put()`.
- Exported provider APIs include `pwmchip_alloc()`, `devm_pwmchip_alloc()`, `__pwmchip_add()`, `__devm_pwmchip_add()`, `pwmchip_remove()`, `pwmchip_put()`, `of_pwm_xlate_with_flags()`, and `of_pwm_single_xlate()`.
- Character device ioctls use `struct pwmchip_waveform` from the UAPI header and the waveform callbacks in `struct pwm_ops`.

## Control Flow
Chip providers allocate a chip with `pwmchip_alloc()` or `devm_pwmchip_alloc()`, set `chip->ops`, then call `pwmchip_add()` or `devm_pwmchip_add()`. Registration validates callbacks, assigns an ID, publishes a class device and optional character device, installs OF translation, and marks the chip operational under its lock. Consumers call `pwm_get()`, which tries OF, ACPI, then lookup tables; the framework requests the selected PWM, initializes cached state from hardware when possible, and adds a supplier link. State application locks the chip, validates the requested state, and dispatches either the waveform callback path or legacy `.apply()` path.

## Dependencies
The core depends on the device model, IDR, mutex/spinlock primitives, OF and ACPI firmware helpers, debugfs, char devices, tracepoints, optional GPIO library support, and PWM UAPI definitions. It calls low-level driver callbacks through `struct pwm_ops` and relies on Kconfig options such as `PWM_DEBUG` and `PWM_PROVIDE_GPIO` to include additional behavior.

## Integration Points
Low-level drivers integrate by registering `struct pwm_chip` instances. Consumers integrate through firmware `pwms` properties, ACPI `pwms` properties, static `pwm_lookup` tables, sysfs exported PWM devices, or the PWM character device. The optional GPIO bridge maps waveform-capable PWM channels to output-only GPIO lines.

## Risks
Concurrency is central: global lookup state uses `pwm_lock`, while per-chip operations use either a spinlock for atomic chips or mutex for sleeping chips. Incorrect low-level callback declarations can make atomic users sleep or make waveform rounding inconsistent. Character device users must request a PWM before manipulating it. Removal forcibly frees requested PWMs and warns, so consumers holding stale references can observe `-ENODEV` after chip removal.

## Test/Build Signals
Build signals include successful compilation of the PWM core with and without `CONFIG_OF`, `CONFIG_ACPI`, `CONFIG_DEBUG_FS`, `CONFIG_PWM_DEBUG`, and `CONFIG_PWM_PROVIDE_GPIO`. Runtime signals include `/sys/class/pwm/pwmchipN`, optional debugfs `pwm`, successful `PWM_IOCTL_*` paths for waveform chips, and trace events from apply/get/waveform helpers. Low-level driver tests should exercise request/free, apply, get-state, exact waveform failure mapping to `-EDOM`, and chip removal while requested.
