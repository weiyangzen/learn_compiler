# Research: sources/linux/arch/arm/boot/dts/allwinner/Makefile

## Purpose
Maintains the large DTB target matrix for Allwinner/Sunxi ARM SoCs, spanning many SoC generations and board variants, and also enables overlay support for selected boards.

## Important APIs/Data Structures
Important build data structures are the many `dtb-$(CONFIG_MACH_SUN*I)` assignments, board-specific `DTC_FLAGS_<name> := -@` overlay-enabling flags, and composite targets such as `sun8i-h2-plus-orangepi-zero-interface-board-dtbs` that combine a base DTB with a `.dtbo` overlay.

## Control Flow
Kbuild activates different DTB groups based on machine-family config symbols like `CONFIG_MACH_SUN4I`, `CONFIG_MACH_SUN8I`, and `CONFIG_MACH_SUNIV`. Overlay-capable boards receive `-@` so symbol metadata is retained for overlay application. The composite `*-dtbs` variables define paired build artifacts rather than standalone single DTBs.

## Dependencies
Depends on a large set of `.dts` and `.dtso/.dtbo` sources across the Allwinner subtree and on DTC overlay support. It also depends on Kbuild evaluating multiple repeated `dtb-*` accumulations correctly; the file contains some duplicated blocks for older families, which Kbuild tolerates by appending them.

## Integration Points
This is the central Allwinner build manifest under the ARM DTS tree. It ties SoC-family Kconfig selections to board coverage and ensures overlay-capable Raspberry Pi–style or Orange Pi interface-board combinations are built with the right metadata.

## Risks
Because the file is long and append-based, duplicates and omissions are easy to introduce. Overlay users depend on the `-@` flags being kept in sync with the boards that ship `.dtbo` companions, and missing entries can silently reduce test/build coverage across many supported devices.

## Test/Build Signals
`make dtbs` should emit the expected `sun*` DTBs for enabled Sunxi families and should produce overlay-aware blobs for entries with `DTC_FLAGS_* := -@`. Duplicate makefile entries usually do not fail the build but can indicate maintenance drift worth reviewing.
