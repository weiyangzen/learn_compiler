# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.h

## Purpose
`bnxt_ptp.h` defines the bnxt PTP/PHC state model, constants, timestamp helpers, PPS pin structures, statistics, and function declarations used by the driver timestamping implementation and TX/RX paths.

## Important APIs/Data Structures
- Clock constants define GRC window mapping, maximum PHC drift, cyclecounter shift/frequency, low/high timer masks, default TX timestamp timeout, and firmware timestamp query bounds.
- PPS helpers include `struct pps_pin`, `struct bnxt_pps`, TSIO pin validation, event type/pin extraction, and PPS timestamp reconstruction macros.
- `struct bnxt_ptp_stats` tracks successful timestamped packets, lost TX timestamps, and atomic timestamp errors.
- `struct bnxt_ptp_tx_req` stores one pending TX timestamp request.
- `struct bnxt_ptp_cfg` is the main PTP state block containing PHC registration data, cyclecounter/timecounter, locks, current time, rollover scheduling, TX timestamp ring state, timestamp filter configuration, mapped registers, timeout, and stats.
- Inline helpers `bnxt_timecounter_cyc2time` and `bnxt_extend_cycles_32b_to_48b` convert hardware cycles to nanoseconds and extend low 32-bit packet timestamps using cached upper bits.

## Control Flow
- Most control flow is in `bnxt_ptp.c`; this header contributes inline read-side time conversion and timestamp-extension logic.
- `BNXT_PTP_INC_TX_AVAIL` serializes TX timestamp slot release with `ptp_tx_lock`.
- `bnxt_timecounter_cyc2time` uses seqlock retry logic to safely read the timecounter while writers adjust or reinitialize it.
- `bnxt_extend_cycles_32b_to_48b` compares a 32-bit timestamp with cached low bits and advances the high portion when rollover is detected.

## Dependencies
- Linux PTP clock kernel and timecounter APIs.
- Firmware HSI macros for timestamp query enables and async PPS event bitfields.
- bnxt local types such as `struct bnxt`, `struct bnxt_napi`, and timestamp completion structures via including source files.

## Integration Points
- Included by `bnxt_ptp.c`, ethtool timestamp reporting, and TX/RX paths that queue or consume hardware timestamps.
- The `bnxt_ptp_cfg` pointer in `struct bnxt` connects this header's state to device initialization, data path timestamping, and cleanup.

## Risks
- Rollover extension assumes `old_time` is refreshed frequently enough; stale high bits can mis-extend packet timestamps.
- Locking helpers must match the write-side seqlock discipline in `bnxt_ptp.c`.
- `BNXT_MAX_TX_TS` is a power-of-two ring size; `NEXT_TXTS` relies on mask wrapping.
- PPS event bit extraction must stay aligned with firmware async event layout.

## Test/Build Signals
- Build validation checks inline helpers against current PTP/timecounter APIs and firmware HSI macro names.
- Runtime signals include correct RX timestamp extension across low-counter rollover, TX timestamp queue accounting, PHC time conversion under concurrent adjustment, and PPS event decoding on supported adapters.
