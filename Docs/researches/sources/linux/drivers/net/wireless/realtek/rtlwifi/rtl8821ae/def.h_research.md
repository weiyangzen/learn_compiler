# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/def.h

## Purpose
This header defines RTL8821AE/RTL8812AE chip constants, rate encodings, chip-version decoding helpers, queue selectors, board feature flags, RF/power enums, VHT subchannel values, and small descriptor/firmware command structures.

## Important APIs/Data Structures
- Rate constants cover legacy CCK/OFDM (`MGN_1M` through `MGN_54M`), HT MCS (`MGN_MCS0` through `MGN_MCS15`), VHT 1SS/2SS/3SS MCS values, SGI MCS aliases, and `MGN_UNKNOWN`.
- Chip feature bits and masks include `CHIP_8812`, `CHIP_8821`, `NORMAL_CHIP`, RF type bits, vendor/cut bits, `IC_TYPE_MASK`, `RF_TYPE_MASK`, and related extractors.
- Version enums identify test and normal TSMC 8812/8821 variants and cut revisions.
- Predicate macros such as `IS_1T1R`, `IS_8812_SERIES`, `IS_VENDOR_8821A_B_CUT`, and related helpers decode chip capabilities.
- Enums define board features, RF operation type, RF power state, power-save mode, power-policy config, PCI interface selection, and descriptor queue selectors.
- `struct phy_sts_cck_8821ae_t` represents CCK PHY status fields, and `struct h2c_cmd_8821ae` describes a firmware H2C command buffer.

## Control Flow
The file is declarative. Runtime control appears where chip-specific code reads a version value, applies the extractor/predicate macros, and selects RF path count, table sets, firmware behavior, or board-specific code paths. Queue selector constants are written into TX descriptors and H2C command structures are passed to firmware command builders.

## Dependencies
- Relies on `BIT()` and kernel integer types supplied by including files.
- Consumers must supply chip version values in the bit layout assumed by the masks and macros.

## Integration Points
- Included by RTL8821AE driver objects listed in the local Makefile, including PHY/RF/HW/FW/TRX code.
- Rate constants integrate with descriptor fill and rate adaptation.
- Chip-version helpers integrate with EFUSE/hardware identification and table selection.
- Board and RF enums feed PHY initialization, power management, and antenna/RF-path decisions.

## Risks
- Macro predicates depend on exact bit encodings; wrong version construction causes incorrect chip-family or RF-path detection.
- Rate values are firmware/hardware ABI constants and must not be renumbered.
- Some macro formatting is complex and lacks extra parentheses around all arguments; changes should preserve expression safety.
- The file mixes 8812 and 8821 definitions, so consumers must guard family-specific behavior correctly.

## Test/Build Signals
- Build signal: all RTL8821AE objects compile with these constants and macros.
- Runtime signal: detected chip family/cut/RF type matches hardware, correct RF path and tables are selected, and TX descriptors carry valid rate and queue selector values.
- Regression signal: wrong version decoding would surface as failed init, missing 5 GHz/VHT capabilities, incorrect RF path count, or broken rate control.
