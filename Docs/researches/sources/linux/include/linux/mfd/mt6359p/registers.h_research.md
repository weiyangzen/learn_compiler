# Research: sources/linux/include/linux/mfd/mt6359p/registers.h

## Purpose

This header defines MT6359P-specific PMIC register offsets and regulator field mappings. It captures the differences from MT6359 for the MT6359P variant, especially regulator ELR, monitor, analog voltage-selection, VGPU11 SSHUB, and trap/TMA key handling.

## Important APIs/Data Structures

The file defines `MT6359P_CHIP_VER` as `0x5930`, raw register offsets such as `MT6359P_HWCID`, `MT6359P_TOP_TRAP`, `MT6359P_TOP_TMA_KEY`, buck/LDO/analog register constants, and field-oriented regulator macros. Important field macros include `MT6359P_RG_BUCK_VCORE_VOSEL_ADDR`, `MT6359P_RG_BUCK_VGPU11_SSHUB_*`, `MT6359P_RG_LDO_VSRAM_*_VOSEL_ADDR`, `MT6359P_RG_LDO_*_EN_ADDR`, `MT6359P_DA_*_B_EN_ADDR`, and `MT6359P_RG_*_VOSEL_*`.

The header also defines `MT6359P_VM_MODE_ADDR`, `MT6359P_TMA_KEY_ADDR`, and `TMA_KEY`, which point consumers at the chip's trap/mode and test-mode access key registers.

## Control Flow

There is no executable flow in the file. Downstream regulator code uses these macros in regmap update sequences: enable a rail, inspect monitor state, select a voltage, or configure companion SSHUB voltage fields. The mode and TMA key constants imply a setup flow where privileged or protected writes may require programming the TMA key before touching selected fields.

## Dependencies

This header is self-contained. It is intended to be consumed by MT6359P-aware MediaTek PMIC/regulator code that already has regmap, masks, and variant selection logic. It should be selected only after chip identification confirms the MT6359P-compatible hardware version.

## Integration Points

The main integration point is the regulator framework via descriptor macros for enable, monitor, and voltage-select fields. MFD probe or variant selection code can use `MT6359P_CHIP_VER` and `MT6359P_HWCID` to select this mapping. The `VM_MODE_ADDR`, `TMA_KEY_ADDR`, and `TMA_KEY` constants integrate with code that unlocks or detects PMIC mode-specific behavior.

## Risks

MT6359P is close enough to MT6359 to tempt sharing, but many offsets are shifted or variant-specific. Accidentally using MT6359 field macros on MT6359P, or vice versa, can program wrong regulators. The global `TMA_KEY` macro is not namespaced with `MT6359P_`, which raises collision risk if another included header defines the same name. Protected-register flows around the TMA key must be handled carefully to avoid leaving the PMIC in an unexpected mode.

## Test/Build Signals

Build signals include successful compilation of MT6359P regulator users and no macro-name collisions around `TMA_KEY`. Runtime signals include correct chip-version detection, regulator enable/status parity, voltage-selection behavior on VCORE, VGPU11, VSRAM, VEMC, and representative LDO rails, and safe access to mode/TMA-key-controlled registers.
