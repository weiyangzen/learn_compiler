# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/def.h

## Purpose
This header defines small RTL8192EE-specific constants and enums for descriptor queues, chip version IDs, RX descriptor count, channel offset encoding, and rate codes. It provides common definitions shared by the RTL8192EE implementation files.

## Important APIs/Data Structures
- `RX_DESC_NUM_92E` sets the RX descriptor ring count to 512.
- Channel offset constants encode don't-care, lower, and upper secondary-channel placement.
- Rate classification macros: `IS_HT_RATE()`, `IS_CCK_RATE()`, and `IS_OFDM_RATE()`.
- `enum version_8192e` identifies test chip, normal chip, and unknown variants.
- `enum rtl_desc_qsel` maps software queue classes to hardware descriptor queue-select values.
- `enum rtl_desc92c_rate` enumerates CCK, OFDM, and HT MCS rate codes used by TX, firmware, and dynamic management paths.

## Control Flow
The header has no runtime flow. Macros are used as inline predicates or constants by descriptor, firmware, and rate-control logic.

## Dependencies
- Uses `DESC92C_*` enum values inside rate macros, so macro correctness depends on enum ordering.
- Consumers must include kernel types/macros as needed; this file itself has only definitions.

## Integration Points
- `dm.c` uses MCS rate constants for dynamic ARFB selection.
- `fw.c` takes `enum version_8192e` from HAL state during firmware write and uses rate definitions indirectly through C2H RA report handling.
- TRX and hardware files in the same module use queue select and rate constants for descriptor programming.

## Risks
- Rate classification macros rely on contiguous enum ranges; adding rates out of order would break predicates.
- Queue-select values are hardware ABI values and should not be renumbered.
- Version constants are used to distinguish chip variants; wrong IDs can choose bad initialization paths in other files.

## Test/Build Signals
- Compile-time signal: all files including `def.h` agree on enum names and rate constants.
- Runtime signals include correct TX descriptor queue selection, rate adaptation behavior, and chip-version-specific initialization in the full RTL8192EE module.
