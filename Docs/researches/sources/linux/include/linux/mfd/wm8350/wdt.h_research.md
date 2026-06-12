# Research: sources/linux/include/linux/mfd/wm8350/wdt.h

## Purpose

`wdt.h` defines the WM8350 watchdog subdevice interface. It exposes watchdog control-register bit masks, the watchdog timeout IRQ index, and the small private state structure used by the watchdog platform driver.

## Important APIs/Data Structures

- `WM8350_WDOG_HIB_MODE` selects watchdog behavior in hibernate mode.
- `WM8350_WDOG_DEBUG` controls watchdog behavior while debugging.
- `WM8350_WDOG_MODE_MASK` covers the watchdog mode field.
- `WM8350_WDOG_TO_MASK` covers the watchdog timeout field.
- `WM8350_IRQ_SYS_WDOG_TO` is the MFD interrupt index for a system watchdog timeout.
- `struct wm8350_wdt` stores the child `struct platform_device *pdev` for the watchdog driver instance.

## Control Flow

The header has no functions or direct execution path. The intended flow is that the watchdog driver receives its platform device from the WM8350 MFD core, programs the watchdog mode/timeout bits using the masks in this file, and handles or exposes timeout events associated with `WM8350_IRQ_SYS_WDOG_TO`.

## Dependencies

- Includes `<linux/platform_device.h>` for `struct platform_device`.
- Relies on a separate WM8350 register access layer for reads and writes; no register address is declared in this header.
- Relies on the WM8350 IRQ subsystem to translate `WM8350_IRQ_SYS_WDOG_TO` into a Linux IRQ if a user needs the timeout interrupt.

## Integration Points

- The watchdog platform driver stores its child device pointer in `struct wm8350_wdt`.
- MFD core registration is expected to instantiate the watchdog platform device.
- Watchdog operations use the bit masks here when updating the WM8350 watchdog control register.
- IRQ setup, if used, must use the WM8350 MFD interrupt mapping rather than treating the numeric constant as a raw IRQ.

## Risks

- Timeout and mode definitions are masks only; callers must know the shift/encoding from the watchdog driver or datasheet before writing values.
- Incorrect masking can overwrite hibernate or debug watchdog behavior in the same register.
- The header does not identify the control register address, so driver code must keep that address synchronized elsewhere.

## Test/Build Signals

- Build coverage comes from compiling the WM8350 watchdog driver that includes this header.
- Static checks should confirm the watchdog driver only writes values masked by `WM8350_WDOG_MODE_MASK` and `WM8350_WDOG_TO_MASK`.
- Runtime validation needs WM8350 hardware or a register-level test harness to confirm timeout programming and watchdog timeout interrupt behavior.
