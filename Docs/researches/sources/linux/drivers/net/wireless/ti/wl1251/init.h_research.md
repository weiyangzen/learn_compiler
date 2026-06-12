# Research: sources/linux/drivers/net/wireless/ti/wl1251/init.h

## Purpose
`init.h` declares wl1251 hardware initialization entry points and defines default EDCA/access-category constants used during firmware TX queue setup.

## Important APIs/Data Structures
The header exposes `wl1251_hw_init()` plus individual initialization helpers for hardware encryption, templates, RX, PHY, beacon filter, PTA, energy detection, beacon broadcast, power authorization, and memory configuration. It defines access category IDs `AC_BE`, `AC_BK`, `AC_VI`, `AC_VO`, `AC_BCAST`, and `NUM_ACCESS_CATEGORIES`, along with CW/AIFS/TXOP defaults.

## Control Flow
There is no executable control flow in this header. Its prototypes mirror the staged order used by `init.c`, allowing `main.c` and tests or future refactors to call either the aggregate initializer or specific stages.

## Dependencies
It includes `wl1251.h` for `struct wl1251` and shared driver constants. The EDCA constants are consumed by `init.c` and relate to queue IDs from ACX/firmware configuration structures.

## Integration Points
`main.c` includes this header to call `wl1251_hw_init()` during `wl1251_op_start()`. `init.c` includes it for local declarations and access-category defaults.

## Risks
The constants are firmware-facing policy values; changing them can alter QoS behavior or break assumptions in firmware queue admission. The enum names are generic within the driver namespace and should remain consistent with `wl1251_tx_get_queue()` mappings.

## Test/Build Signals
Compilation of `init.c` and `main.c` validates prototype consistency. Runtime signs are successful ACX queue configuration and expected EDCA behavior under traffic for BE/BK/VI/VO queues.
