# Research: sources/linux/drivers/watchdog/at91sam9_wdt.h

## Purpose
This header defines AT91SAM9 and SAM9X60 watchdog register offsets and bit fields used by the AT91SAM9 watchdog driver.

## Important APIs/Data Structures
The file defines control, mode, status, value, window-level, interrupt-enable, interrupt-disable, and interrupt-status offsets such as `AT91_WDT_CR`, `AT91_WDT_MR`, `AT91_WDT_SR`, `AT91_SAM9X60_VR`, `AT91_SAM9X60_WLR`, `AT91_SAM9X60_IER`, `AT91_SAM9X60_IDR`, and `AT91_SAM9X60_ISR`. Important bit helpers include `AT91_WDT_KEY`, `AT91_WDT_WDRSTT`, `AT91_WDT_SET_WDV()`, `AT91_WDT_SET_WDD()`, `AT91_WDT_WDFIEN`, `AT91_WDT_WDRSTEN`, `AT91_WDT_WDRPROC`, `AT91_WDT_WDDIS`, halt bits, SAM9X60 period/minimum restart bits, and `AT91_SAM9X60_SET_COUNTER()`.

## Control Flow
The header has no runtime control flow. It supplies constants consumed by `at91sam9_wdt.c` for mode-register construction, watchdog resets, status reads, interrupt handling, and SAM9X60-specific register interpretation.

## Dependencies
It depends only on `<linux/bits.h>` for `BIT()` macros and is guarded by `AT91_WDT_H`.

## Integration Points
`at91sam9_wdt.c` includes this header and uses its masks to parse existing watchdog mode, build requested mode from devicetree, reload the watchdog with the key, and identify interrupt/status conditions.

## Risks
Incorrect register masks are high impact because watchdog mode registers may be write-once and can control reset behavior. Some bit positions differ between classic AT91 and SAM9X60 definitions, so call sites must choose the correct symbols for the target hardware.

## Test/Build Signals
Build signals are clean inclusion by the AT91SAM9 watchdog driver. Runtime signals are indirect: watchdog reload writes must include `AT91_WDT_KEY | AT91_WDT_WDRSTT`, mode values should set `WDV`/`WDD` fields correctly, and interrupt/status handling should use the expected underflow/error bits.
