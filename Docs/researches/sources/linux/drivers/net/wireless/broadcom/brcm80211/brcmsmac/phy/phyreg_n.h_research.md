# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phyreg_n.h

## Purpose
This header defines N-PHY table IDs, register bit masks, radio-sequence commands, RSSI selectors, gain-code masks, and per-core register-address helper macros.

## Important APIs/Data Structures
- `NPHY_TBL_ID_*` constants identify PHY tables for gain, antenna switch control, IQ local, noise variance, sample play, TX power control, and PAPD epsilon/scalar data.
- `NPHY_TO_BPHY_OFF`, band-control, RF control, classifier, IQ flip, sample command, and power-control masks describe individual register fields.
- `NPHY_RfseqTrigger_*` and `NPHY_RfseqStatus_*` constants model radio-sequence triggers and completion bits.
- `NPHY_RFSEQ_CMD_*` and `NPHY_REV3_RFSEQ_CMD_*` enumerate radio-sequence opcodes, with wider command space for revision 3.
- `NPHY_RSSI_SEL_*`, `NPHY_RAIL_*`, and revision-7 gain/override masks describe receive-signal and gain-control encodings.
- `NPHY_Iqest*AccLo/Hi(core)` macros map a core index to IQ-estimation accumulator register addresses.

## Control Flow
The header has no runtime control flow. Conditional expression macros choose register addresses based on whether `core == 0`; otherwise the constants are static register field encodings.

## Dependencies
- The file is self-contained and does not include other headers.
- It depends on the N-PHY hardware register/table layout understood by the rest of the driver.

## Integration Points
- Included by N-PHY implementation code and common PHY code that initializes tables, drives RF sequences, reads IQ-estimation accumulators, and configures classifier/gain behavior.
- The table IDs align with `phytbl_n.c` descriptor entries that name destination table IDs and offsets.
- Radio-sequence command constants are used with PHY register writes that trigger RX/TX transitions and gain updates.

## Risks
- Many constants are raw numeric hardware encodings; compile-time type checking cannot prevent wrong-table or wrong-revision use.
- Core-selection macros treat any nonzero core as core 1, so callers must validate core indices before use.
- Revision-specific RF sequence command values differ; using base commands on rev3+ paths can program unintended sequence entries.

## Test/Build Signals
- Syntax or macro-name issues surface during compilation of N-PHY code.
- Functional validation comes from table loading, RF sequence completion status, IQ estimation reads, and channel bring-up paths.
- Revision coverage is important because several constants only apply to rev3 or rev7 hardware behavior.
