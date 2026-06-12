# Research: sources/linux/arch/mips/include/asm/mach-bcm47xx/bcm47xx_board.h

## Purpose
This header defines the BCM47xx board taxonomy used by board-detection code. It enumerates a large set of vendor/product variants and exposes simple APIs for detecting the active board and retrieving its enum value or printable name.

## Important APIs/Data Structures
The central data structure is `enum bcm47xx_board`, capped by `BCM47XX_BOARD_UNKNOWN` and `BCM47XX_BOARD_NO`. The callable interface is `bcm47xx_board_detect()`, `bcm47xx_board_get()`, and `bcm47xx_board_get_name()`, plus the display constraint `BCM47XX_BOARD_MAX_NAME`.

## Control Flow
Board-detection code runs once during platform init, classifies the device into one enum constant, and caches that result for later queries. Subsequent platform/device setup code can branch on the enum or use the name string for logging and user-visible identification.

## Dependencies
This header is self-contained and uses no external structs. Its real dependency is on whatever detection logic maps NVRAM/SPROM or bus information onto the enum values, but that logic is only referenced through the declared functions.

## Integration Points
It integrates with machine setup, LED/button/flash quirks, and any board-specific registration logic that needs a stable identity token. Because the enum spans many vendors, it serves as the common vocabulary across otherwise unrelated BCM47xx boards.

## Risks
Long enumerations like this are vulnerable to drift: adding a new board without updating the detection logic or name table produces wrong classification or fallback to `UNKNOWN`. The fixed maximum name length is another maintenance boundary that supporting code must honor.

## Test/Build Signals
Compile-time signals are limited to enum/function visibility. Runtime validation is correct classification on known hardware, stable printable board names, and absence of misidentification when multiple devices share similar NVRAM metadata.
