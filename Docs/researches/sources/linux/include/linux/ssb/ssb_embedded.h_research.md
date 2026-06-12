# Research: sources/linux/include/linux/ssb/ssb_embedded.h

## Purpose
This header declares embedded SSB helper APIs for watchdog and GPIO operations at the bus level.

## Important APIs/Data Structures
The APIs are `ssb_watchdog_timer_set()`, `ssb_gpio_in()`, `ssb_gpio_out()`, `ssb_gpio_outen()`, `ssb_gpio_control()`, `ssb_gpio_intmask()`, and `ssb_gpio_polarity()`. They operate on `struct ssb_bus`.

## Control Flow
Callers pass a bus plus masks and values. Implementations route the request to the available embedded service core, typically ChipCommon or Extif, and return the resulting register value.

## Dependencies
It depends on `ssb.h`, embedded SSB support, and whichever bus core supplies watchdog/GPIO registers.

## Integration Points
The header is used by Broadcom embedded board code and drivers needing platform watchdog or GPIO access through the SSB bus abstraction.

## Risks
Risks include calling GPIO helpers before the bus service core is initialized, conflicting GPIO ownership, watchdog timer misprogramming, and assuming every embedded SSB bus has the same backing GPIO core.

## Test/Build Signals
Signals include SSB embedded builds, GPIO direction/value/intmask tests, watchdog programming tests, and boards with both ChipCommon and Extif paths.
