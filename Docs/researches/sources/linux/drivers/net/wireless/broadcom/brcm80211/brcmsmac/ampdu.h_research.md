# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.h

## Purpose
This header declares the brcmsmac AMPDU module interface and the per-aggregation-session state used by the TX path.

## Important APIs/Data Structures
`struct brcms_ampdu_session` tracks the parent `brcms_c_info`, queued SKBs, maximum aggregate length, maximum aggregate frame count, current aggregate length, and DMA length. Declared functions reset/add/finalize a session, attach/detach module state, process TX status, update BA template MAC address, and update AMPDU shared memory.

## Control Flow
The header defines the intended sequence: reset a session, repeatedly add frames until full, finalize the aggregate, submit it through lower TX code, and later process status through `brcms_c_ampdu_dotxstatus()`. Implementation details live in `ampdu.c`.

## Dependencies
It relies on brcmsmac core types, SKB queues, `struct scb`, and `struct tx_status` being visible to including implementation files.

## Integration Points
The header is consumed by main TX scheduling and status paths. It is the public contract for the AMPDU implementation compiled into `brcmsmac.o`.

## Risks
Callers must initialize sessions with `brcms_c_ampdu_reset_session()` before use. The queue in `brcms_ampdu_session` owns SKB ordering during aggregation; misuse can break TX completion and status reporting. Function signature changes affect multiple TX path users.

## Test/Build Signals
Build coverage comes from users of the AMPDU API. Runtime signals are successful aggregate formation, correct mac80211 TX status, and clean detach without leaked SKBs or module state.
