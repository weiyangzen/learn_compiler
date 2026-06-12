# Research: sources/linux/drivers/interconnect/mediatek/Kconfig

## Purpose
This Kconfig file defines build options for MediaTek interconnect support, centered on DVFSRC-backed EMI bandwidth voting and SoC-specific node tables.

## Important APIs/Data Structures
It declares `INTERCONNECT_MTK` as the family gate, `INTERCONNECT_MTK_DVFSRC_EMI` as the common EMI provider, and SoC symbols `INTERCONNECT_MTK_MT8183`, `INTERCONNECT_MTK_MT8195`, and `INTERCONNECT_MTK_MT8196`.

## Control Flow
The common family option depends on `ARCH_MEDIATEK || COMPILE_TEST`. The DVFSRC EMI driver depends on `INTERCONNECT_MTK && MTK_DVFSRC`. Each SoC driver depends on `INTERCONNECT_MTK_DVFSRC_EMI`, so the shared probe/remove implementation is available.

## Dependencies
The main external dependency is MediaTek DVFSRC support. The SoC symbols also require dt-binding headers and platform device matching in their corresponding `.c` files.

## Integration Points
Symbols are consumed by `mediatek/Makefile`, which builds `icc-emi.o` and SoC-specific objects. Device tree compatible strings in SoC files select the right `mtk_icc_desc`.

## Risks
The dependency chain prevents SoC drivers without DVFSRC support, which is correct for this implementation but excludes any future non-DVFSRC MediaTek interconnect provider until a new option is added.

## Test/Build Signals
`COMPILE_TEST` gives family-level coverage, but actual SoC drivers need `MTK_DVFSRC`. Configuration should be cross-checked with Makefile rules, especially for MT8196.
