# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar953x_initvals.h

## Purpose
This header provides static hardware initialization values for QCA953x/AR953x-family ath9k devices. It is a data-only initvals header: the driver consumes the arrays to program MAC, baseband, radio, RX gain, TX gain, and mode-specific register settings during hardware bring-up and channel/mode changes.

## Important APIs/data structures
- Header guard: `INITVALS_953X_H`.
- Alias macros map several QCA953x tables to shared AR9300/AR955x tables: `qca953x_1p0_mac_postamble`, `qca953x_1p0_soc_preamble`, `qca953x_1p0_soc_postamble`, common RX gain tables, fast-clock tables, and RX gain bounds.
- Core register tables are `static const u32` arrays with two columns, usually `{ register, allmodes }`.
- Mode-dependent tables are `static const u32` arrays with five columns, usually `{ register, 5G_HT20, 5G_HT40, 2G_HT40, 2G_HT20 }`.
- Key symbols include `qca953x_1p0_mac_core`, `qca953x_1p0_baseband_core`, `qca953x_1p0_baseband_postamble`, `qca953x_1p0_radio_core`, `qca953x_1p0_radio_postamble`, 1.0/1.1 XPA and no-XPA TX gain tables, and 2.0 baseband/RX/TX gain tables.

## Control flow
There is no executable control flow in this file. Runtime control comes from ath9k hardware initialization code that selects a table based on chip revision, band, channel width, external PA availability, and gain configuration, then iterates rows and writes register/value pairs.

## Dependencies
- Requires kernel integer type `u32` to be in scope before inclusion.
- Several `#define` aliases depend on shared initval symbols such as `ar9300_2p2_*` and `ar955x_1p0_*` being visible in the compilation unit that includes this header.
- The table layout depends on ath9k initval consumer logic interpreting two-column, three-column, and five-column arrays consistently.

## Integration points
- Integrates with ath9k AR9003-family hardware attach/reset paths that select initvals by chipset and revision.
- The `qca953x_2p0_*` tables allow later silicon to override selected 1.x register programming.
- The gain tables integrate with board configuration choices such as XPA/no-XPA and RX gain path selection.

## Risks
- Register tables are opaque hardware programming data; single-value edits can silently break RF performance, regulatory behavior, calibration, or device boot.
- Alias macros hide cross-file dependencies: renaming or removing a shared table will break this header even though the referenced symbol is not defined here.
- Table column order must remain aligned with the initval writer. A width/order mismatch could program 5 GHz values on 2 GHz paths or HT20 values on HT40 paths.

## Test/build signals
- Build signal: successful ath9k compilation confirms the aliases resolve and array dimensions match the consumers.
- Runtime signal: QCA953x devices should initialize, reset, associate, and pass RX/TX traffic across supported 2 GHz/5 GHz modes without calibration or gain warnings.
- Regression checks should include silicon-revision-specific paths, especially 1.0/1.1/2.0 table selection and XPA/no-XPA TX gain variants.
