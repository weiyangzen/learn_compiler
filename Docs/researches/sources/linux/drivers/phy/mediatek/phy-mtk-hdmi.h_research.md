# Research: sources/linux/drivers/phy/mediatek/phy-mtk-hdmi.h

## Purpose
- Declares shared structures and extern configuration objects for the MediaTek HDMI PHY composite driver.
- Provides the contract between the common HDMI probe and SoC-specific HDMI implementations.

## Important APIs/Data Structures
- `struct mtk_hdmi_phy_conf` contains clock flags, PLL default-off behavior, optional regulator descriptor, clock ops, TMDS callbacks, and optional configure callback.
- `struct mtk_hdmi_phy` stores MMIO registers, device pointer, selected config, PLL clock and hardware, regulator device, cached PLL rate, drive impedance values, ibias values, and high-TMDS state.
- `to_mtk_hdmi_phy()` is declared for clock callbacks.
- Extern configs are declared for MT8195, MT8173, and MT2701.

## Control Flow
- This header has no executable flow.
- It defines the callback dispatch path used by `phy-mtk-hdmi.c` and the SoC-specific clock ops.

## Dependencies
- Includes common clock, delay, syscon, module, generic PHY, platform, regulator, and type headers needed by shared HDMI code.

## Integration Points
- Included by the common HDMI driver and all three SoC-specific HDMI implementation files.
- The Makefile must link all files that provide the declared extern configs.

## Risks
- Changes to this structure layout affect every HDMI PHY implementation.
- Optional function pointers require defensive checks in common code to avoid null callbacks.

## Test/Build Signals
- Build signal is successful compilation of all HDMI objects using the shared declarations.
- Runtime validation is indirect through correct callback dispatch for each compatible.
