# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/11n_aggr.h

## Purpose

This header declares mwifiex 802.11n aggregation constants and entry points for A-MSDU aggregate/deaggregate handling.

## Important APIs/Data Structures

- `PKT_TYPE_AMSDU` identifies firmware packet type `0xE6`.
- `MIN_NUM_AMSDU` defines the minimum aggregate count threshold used by aggregation policy elsewhere.
- `mwifiex_11n_deaggregate_pkt()` declares the receive-side deaggregation helper.
- `mwifiex_11n_aggregate_pkt()` declares the transmit-side aggregate builder and documents that it releases `priv->wmm.ra_list_spinlock`.

## Control Flow

- TX WMM scheduling calls `mwifiex_11n_aggregate_pkt()` with an RA list and index while holding the RA-list lock.
- RX dispatch paths can use `mwifiex_11n_deaggregate_pkt()` to split incoming AMSDU packets.
- The `PKT_TYPE_AMSDU` value is shared with TxPD/RxPD packet-type checks.

## Dependencies

- Depends on mwifiex core types `mwifiex_private` and `mwifiex_ra_list_tbl`.
- Uses sparse/lock annotation `__releases()` to describe lock transfer.
- Consumers need sk_buff and firmware packet structures from common mwifiex headers.

## Integration Points

- Included by `11n.h` so aggregation declarations are available with the broader 11n interface.
- `PKT_TYPE_AMSDU` is used by both TX aggregation and RX reorder/dispatch paths.
- WMM lock ownership is part of the function contract and must be observed by callers.

## Risks

- The lock-release annotation is semantically important: callers must not unlock again after `mwifiex_11n_aggregate_pkt()` returns.
- `PKT_TYPE_AMSDU` is firmware-visible; changing it would break TxPD/RxPD interpretation.
- Header-only constants provide little validation of minimum aggregation policy unless exercised by WMM tests.

## Test/Build Signals

- Build signal: sparse can use the `__releases()` annotation to catch lock misuse in callers.
- Runtime signal: TX aggregation and RX AMSDU dispatch both depend on the same packet type value.
- Link signal: the declared deaggregate function must be provided by another mwifiex object in the full driver build.
