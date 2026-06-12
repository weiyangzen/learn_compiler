# Research: sources/linux/drivers/net/wireless/ath/ath10k/targaddrs.h

## Purpose
Defines target RAM host-interest addresses, the `host_interest` shared structure, and option/board-size macros used by host and firmware to coordinate boot, diagnostics, board data, power, SDIO features, and firmware modes.

## Important APIs/Data Structures
`QCA988X_HOST_INTEREST_ADDRESS`, `HOST_INTEREST_MAX_SIZE`, and `struct host_interest` are central. `HI_ITEM()` computes stable offsets. Macros cover `hi_option_flag`, `hi_option_flag2`, reset flags, ACS flags, SDIO crash dump enhancement flags, console flags, SMPS, WOW extension packing/unpacking, early allocation, low-power listen, and board data sizes for QCA/WCN targets.

## Control Flow
This header has no executable flow. Host code computes offsets into target RAM and reads/writes them via BMI or diagnostic windows. Firmware interprets the same offsets during boot and crash reporting.

## Dependencies
Includes ath10k hardware definitions and assumes fixed 32-bit field widths. Several macros reference target-side `HOST_INTEREST`, making the file usable by firmware/assembler-style environments as well as host C.

## Integration Points
SDIO crash dump support reads `hi_failure_state` and `hi_option_flag2`; SDIO mailbox setup reads `hi_acs_flags`; firmware boot uses board data, option flags, reset flags, and code-swap hints. Board data sizing feeds core firmware loading decisions.

## Risks
Field ordering is a firmware ABI and must remain stable with additions only at the end. Miscomputed offsets can corrupt target configuration or crash dump reads. Some bit definitions overlap by design for different contexts, so callers must use the correct host-interest field.

## Test/Build Signals
Compile signals are weak because most values are constants. Runtime signals include successful BMI/diagnostic host-interest access, correct board data upload, SDIO feature negotiation, and meaningful crash register dump addresses.
