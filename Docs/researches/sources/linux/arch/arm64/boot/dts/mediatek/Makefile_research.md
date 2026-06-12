# Research: sources/linux/arch/arm64/boot/dts/mediatek/Makefile

## Purpose
This Makefile is the ARM64 MediaTek DTS build manifest. It enumerates a large set of DTBs and DT overlays, and it also defines several composed DTB outputs assembled from base DTBs plus `.dtbo` overlays.

## Important APIs/data structures
The file contains several Kbuild data patterns:

- 130 `dtb-$(CONFIG_ARCH_MEDIATEK) += ...` registrations.
- 13 `*-dtbs := ...` composition variables that combine a base DTB with one or more overlays.
- 7 `DTC_FLAGS_<target> := -@` assignments enabling overlay symbol support for selected base trees.

The manifest spans many SoC families and boards, including:

- Early EVB/reference platforms such as `mt2712-evb`, `mt6755-evb`, `mt6797-evb`.
- Router/networking platforms like `mt7622`, `mt7986`, and `mt7988`.
- Chromebook and laptop-oriented trees under `mt8183`, `mt8186`, `mt8188`, `mt8192`, and `mt8195`.
- Genio, Radxa, and Kontron boards in newer families.

The composition variables are important pseudo-data structures:

- `mt7986a-bananapi-bpi-r3-emmc-nand-dtbs`, `...-emmc-nor-dtbs`, `...-sd-nand-dtbs`, `...-sd-nor-dtbs`
- `mt7988a-bananapi-bpi-r4-*` and `...-pro-*` combinations
- `mt8395-radxa-nio-12l-8-hd-panel-dtbs`

These variables define multi-artifact merge inputs for generated final DTBs.

## Control flow
Kbuild-level flow is more involved than in the smaller vendor Makefiles:

1. `CONFIG_ARCH_MEDIATEK` gates the main registration of raw `.dtb` and `.dtbo` targets.
2. `*-dtbs := ...` variables declare composition recipes that pair a base DTB with overlays.
3. The matching composed `.dtb` target is then added to `dtb-$(CONFIG_ARCH_MEDIATEK)`.
4. `DTC_FLAGS_<base> := -@` enables symbol generation needed for overlay application on selected base trees.

There is still no imperative shell logic, but there is clear declarative build orchestration for overlay-capable outputs.

## Dependencies
- Kbuild `dtb-*`, per-target `DTC_FLAGS_*`, and `*-dtbs` composition conventions.
- `CONFIG_ARCH_MEDIATEK`.
- All referenced DTS and DT overlay source files.
- DT compiler support for overlays and symbol emission via `-@`.

## Integration points
- Top-level ARM64 DT build system consumes this file to discover MediaTek outputs.
- Overlay-capable board packaging for BPI R3, BPI R4, and Radxa NIO relies on the composition variables declared here.
- Board enablement is expressed centrally, so this file is a major inventory point for MediaTek platform support.

## Risks
- The file is large and manually curated, which raises the chance of drift, duplicate registrations, or stale overlay compositions.
- Overlay compositions depend on base-target `DTC_FLAGS_* := -@`; forgetting those flags would break mergeability without necessarily making the base DTB invalid.
- Because both raw overlays and final composed DTBs are listed, maintainers must keep multiple target layers synchronized.
- The manifest mixes many product lines, so local edits can have wide build-surface impact.

## Test/build signals
- `make dtbs` with `CONFIG_ARCH_MEDIATEK=y` is the primary validation path and exercises both raw and composed targets.
- The presence of explicit `DTC_FLAGS_* := -@` is a strong signal that overlay builds are intended and supported here.
- Successful generation of the composed `*.dtb` outputs is a stronger signal than base DTB compilation alone.
