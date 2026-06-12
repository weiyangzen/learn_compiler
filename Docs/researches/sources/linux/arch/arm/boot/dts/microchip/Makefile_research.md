# Research: sources/linux/arch/arm/boot/dts/microchip/Makefile

## Purpose
Defines the DTB target matrix for Microchip/Atmel ARM platforms across AT91SAM, SAMA5, SAMA7, LAN966x, and related families, while also enabling overlay metadata for selected boards.

## Important APIs/Data Structures
Important build structures are many `DTC_FLAGS_<board> := -@` overlay flags and grouped `dtb-$(CONFIG_SOC_...)` assignments for `AT91RM9200`, `AT91SAM9`, `SAM9X60`, `SAM9X7`, `SAM_V7`, `SAMA7D65`, `SAMA7G5`, and `LAN966` families.

## Control Flow
Kbuild enables distinct board groups based on SoC-family config symbols. Boards that need Device Tree overlays or symbol retention receive `-@`. The file therefore blends conditional target selection with per-board compiler flag adjustments.

## Dependencies
Depends on a large DTS inventory and on Microchip pin-function headers such as `sama5d2-pinfunc.h`, `sama7d65-pinfunc.h`, and `sama7g5-pinfunc.h` used by the board descriptions. It also relies on DTC overlay support.

## Integration Points
This is the central Microchip ARM DTS manifest, mapping a long-lived Atmel/Microchip product line into explicit DTB outputs. It is tightly coupled to the platform binding headers that provide symbolic pinmux encodings for these boards.

## Risks
The large family spread makes stale target coverage likely if new boards are added unevenly. Overlay-related `-@` flags are easy to miss and produce regressions that are only visible when overlays are applied at runtime, not at compile time.

## Test/Build Signals
Builds should emit the listed `at91-*`, `sama*`, and `lan966x-*` DTBs for enabled families, with overlay-enabled boards compiled using `-@`. DTC failures commonly reflect downstream DTS or pinctrl binding issues rather than makefile logic itself.
