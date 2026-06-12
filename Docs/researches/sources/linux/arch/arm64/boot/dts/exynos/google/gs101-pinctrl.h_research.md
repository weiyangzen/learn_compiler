# Research: sources/linux/arch/arm64/boot/dts/exynos/google/gs101-pinctrl.h

## Purpose
This header defines GS101-specific pinctrl constants for Google Tensor/GS101 device trees. It mirrors the structure of the generic Exynos pinctrl header but narrows the value set to what GS101 actually uses.

## Important APIs/Data Structures
The exported macros cover pull mode (`GS101_PIN_PULL_*`), power-down behavior (`GS101_PIN_PDN_*`), drive strength in milliamps (`GS101_PIN_DRV_*`), and mux function selection (`GS101_PIN_FUNC_*`). Compared with the generic Exynos header, the drive-strength API is simplified and expressed directly as 2.5/5/7.5/10 mA levels.

## Control Flow
The header participates during DTS preprocessing only. GS101 board DTS files include it, embed the constants into pinctrl properties, and the resulting DTB values later guide the GS101 pin controller during boot and runtime state changes.

## Dependencies
It depends on the GS101 pinctrl binding and on Google board DTS files selecting it instead of the generic Exynos family when GS101-specific numeric semantics are required.

## Integration Points
Integration is local to the GS101 subtree but important because those board DTS files are built from a child directory that still hangs off the Samsung Exynos DTS hierarchy. The header therefore specializes a shared ecosystem without changing the parent build mechanics.

## Risks
The risk is semantic substitution: GS101 looks Exynos-like enough that authors may assume the generic constants are interchangeable. If they are not, pin electrical characteristics can be wrong even though the DTS syntax remains valid.

## Test/Build Signals
The immediate signal is that GS101 board DTS files preprocess and compile with the expected include path. Hardware-level validation comes from correct pinmux and pad characteristics on Oriole and Raven devices.
