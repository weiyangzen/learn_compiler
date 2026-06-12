# Research: sources/linux/arch/mips/bcm47xx/board.c

## Purpose
This file implements BCM47xx board identification by matching NVRAM key/value combinations against a large static database of known routers and embedded devices.

## Important APIs/Data Structures
- Static descriptor types `bcm47xx_board_type_list1/2/3` and the mutable `bcm47xx_board_store`.
- Large lookup tables keyed by NVRAM variables such as `model_name`, `hardware_version`, `productid`, `ModelId`, `board_id`, and multi-field `boardtype` tuples.
- Public APIs: `bcm47xx_board_detect()`, `bcm47xx_board_get()`, and `bcm47xx_board_get_name()`.

## Control Flow
`bcm47xx_board_detect()` first checks whether detection has already run, then probes NVRAM availability by attempting to read `boardtype`. If NVRAM is ready, it calls `bcm47xx_board_get_nvram()`, which walks the lookup tables in a fixed priority order and returns the first matching board descriptor. The detected enum and printable name are copied into the persistent `bcm47xx_board` store. Callers later retrieve the board enum or string through exported accessor functions.

## Dependencies
- BCM47xx NVRAM access helpers from `<bcm47xx.h>`.
- Public board enum definitions from `<bcm47xx_board.h>`.
- Linux string helpers and export macros.

## Integration Points
Other BCM47xx subsystems, including button and LED registration, depend on this file to classify the hardware before picking per-board GPIO layouts.

## Risks
- Matching is heuristic and order-sensitive; if multiple NVRAM signatures overlap, earlier tables win.
- Unknown or partially supported boards fall back to `BCM47XX_BOARD_UNKNOWN`, which is safe but leaves higher-level peripherals unconfigured.
- The detection function intentionally returns early if NVRAM is not ready yet, so callers must tolerate delayed identification.

## Test/Build Signals
- Runtime signals include the reported board name and subsequent successful board-specific peripheral registration.
- New board support typically requires extending these static lookup tables and validating the chosen key priority.
