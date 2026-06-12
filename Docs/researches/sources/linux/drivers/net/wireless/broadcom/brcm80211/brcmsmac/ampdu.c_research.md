# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.c

## Purpose
This file implements A-MPDU aggregation support for brcmsmac transmit paths. It manages aggregation policy, per-session MPDU accumulation, transmit-header fixups, block-ack status processing, retry decisions, FIFO preloading feedback, and shared-memory updates.

## Important APIs/Data Structures
`struct ampdu_info` holds module state: per-TID enable flags, BA window sizes, retry limits, MPDU density, max PDU policy, duration, RX factor, maximum TX length table, fallback policy, FIFO preload state, and the parent `brcms_c_info`. `struct brcms_fifo_info` tracks per-FIFO underflow/preload statistics and MCS-to-AMPDU limits. Public APIs include attach/detach, `brcms_c_ampdu_reset_session()`, `brcms_c_ampdu_add_frame()`, `brcms_c_ampdu_finalize()`, `brcms_c_ampdu_dotxstatus()`, `brcms_c_ampdu_macaddr_upd()`, `brcms_c_aggregatable()`, `brcms_c_ampdu_shm_upd()`, and `brcms_c_ampdu_flush()`.

## Control Flow
Attach initializes default TID aggregation policy, BA window sizes, retry limits, RX factor, maximum TX-length tables, and FIFO preload state. TX aggregation starts with `brcms_c_ampdu_reset_session()`, then each frame is tested in `brcms_c_ampdu_add_frame()` for length, frame count, priority, MCS, and FIFO limits; accepted frames are marked as middle MPDUs. `brcms_c_ampdu_finalize()` fixes the last and first MPDU headers, adjusts PLCP lengths, RTS/CTS durations, fallback flags, and preload size. TX status handling reads second-level status for block-ack cases, walks aggregated packets, reports ACKed frames to mac80211, retries eligible misses, or reports failures. Underflow feedback adjusts FIFO preload and maximum AMPDU size.

## Dependencies
It depends on mac80211 TX metadata/status APIs, Broadcom rate/PLCP helpers, SCB state, D11 TX headers and status fields from `d11.h`, DMA queue helpers, shared-memory accessors, antenna selection, PHY channel helpers, and tracepoints from `brcms_trace_events.h`.

## Integration Points
The TX path calls session helpers while building DMA submissions. Hardware interrupt/status handling calls `brcms_c_ampdu_dotxstatus()`. The module updates ucode shared memory for BA templates and watchdog/symbol limits, reports per-frame TX status to mac80211, and informs antenna selection from completed TX descriptors.

## Risks
Aggregation header manipulation is highly format-sensitive; wrong PLCP length, delimiter, or TXC_AMPDU state can corrupt transmissions. Retry handling must preserve DMA queue ownership and SKB status lifetimes. Underflow adaptation uses hardware counters and can reduce aggregation if miscomputed. TID indexing assumes valid 802.1D priorities. The code has timing-sensitive polling for second-level TX status.

## Test/Build Signals
Build validates dependencies on D11 definitions, mac80211, DMA, and tracepoint stubs. Runtime validation should include HT traffic with aggregation enabled, mixed priorities, fallback rates, RTS/CTS aggregation, block-ack success and timeout paths, TX underflow events, AMPDU flush during station teardown, and mac80211 TX status accounting.
