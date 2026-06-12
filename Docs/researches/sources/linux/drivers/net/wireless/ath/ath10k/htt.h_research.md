# Research: sources/linux/drivers/net/wireless/ath/ath10k/htt.h

## Purpose

This header defines the ath10k HTT protocol contract, message layouts, descriptor formats, runtime HTT state, operation vectors, and public HTT APIs. It is the central interface between HTT TX/RX implementations, HTC transport, firmware message parsing, RX descriptor abstraction, and ath10k data-path control.

## Important APIs/data structures

- Host-to-target messages include version request, TX frame, RX ring configuration, stats request, sync, aggregation config, fragment descriptor bank config, legacy management TX, and TX fetch response.
- TX descriptors include `struct htt_data_tx_desc`, `struct htt_data_tx_desc_64`, fragment descriptors, MSDU extension descriptors, checksum flags, TID encoding, and completion request bits.
- RX setup structs describe 32-bit and 64-bit RX rings, descriptor offsets, ring flags, fill levels, and firmware shadow indexes.
- Target-to-host message enums cover firmware-family-specific raw IDs and common `enum htt_t2h_msg_type` values.
- Response payload structs cover version confirmation, RX indications, RX flush, peer map/unmap, security indications, RX ADDBA/DELBA, TX completions, rate-control updates, fragments, PN/offload/in-order indications, pktlog, channel changes, TX fetch, mode switch, and peer TX stats.
- `struct ath10k_htt` holds runtime state for endpoint ID, target version, T2H mapping, RX ring DMA state, TX pending IDR/FIFO and waitqueue, batch queues, RX status template, fragment descriptors, TX buffers, host queue state, op vectors, and completion/bundling flags.
- `struct ath10k_htt_tx_ops` and `struct ath10k_htt_rx_ops` abstract hardware/firmware-specific TX and RX operations.
- `struct ath10k_htt_rx_desc_ops` abstracts v1/v2 RX descriptor layouts with mandatory size/payload offset fields and optional accessors.

## Control flow

The header supports a layered flow: HTT code allocates/configures TX and RX resources through op vectors, sends H2T command structs over HTC, receives T2H response structs from HTC, translates firmware-specific message IDs through the selected mapping table, and dispatches to TX/RX handlers. Inline wrappers enforce optional-op behavior, returning `-EOPNOTSUPP`, no-op, `NULL`, `0`, or default v1 descriptor accessors when an operation is absent.

RX buffer handling uses an HTT-owned ring with host sk_buff tracking, DMA address rings, firmware-visible allocation index, software read indexes, refill timer, and a lock protecting ring state. TX handling tracks pending MSDUs through `idr`, counters, FIFO completion status, and optional host queue state exposed to firmware for pull-mode scheduling.

## Dependencies

The header depends on Linux DMA pools, hash tables, kfifo, interrupts, and mac80211. It includes `htc.h`, `hw.h`, and `rx_desc.h`, tying HTT to the HTC transport, hardware parameters, and RX hardware descriptor definitions. It declares APIs implemented by HTT TX/RX source files and consumed by core ath10k data-path code.

## Integration points

HTC integration is through endpoint callbacks and `ath10k_htt_connect()`. TX integration uses `ath10k_htt_tx()`, management TX, pending-ID allocation/free, TX completion handlers, TX fetch response, and mac80211 TXQ update/recalc/sync helpers. RX integration uses RX allocation/free/refill, T2H message handlers, completion task processing, high-latency RX indication handling, pktlog completion, and RX descriptor accessors. Firmware setup uses version request, stats request, fragment descriptor bank config, RX ring config, and aggregation config messages.

## Risks

Many structs are packed firmware ABIs with endian-specific fields and flexible arrays; layout or length mistakes can break host-firmware communication. The header mixes 32-bit and 64-bit DMA address formats, so callers must match hardware capability and op selection. RX descriptor defaults assume v1 layout unless hardware provides overrides. Ring sizes, fill levels, and cache-line constraints are performance and correctness sensitive. Pending TX accounting must remain synchronized with completion paths to avoid leaks, stalls, or premature teardown.

## Test/build signals

Build signals include successful compilation of HTT TX/RX implementations against all structs, inline wrappers, and exported prototypes. Runtime signals include HTT setup completing, RX ring refill maintaining fill level under traffic, TX pending counters returning to zero on teardown, valid peer map/unmap and TX completion processing, working descriptor access on qca988x/qca99x0/wcn3990 families, and correct `-EOPNOTSUPP` behavior when an optional op is not provided.
