# Research: sources/linux/drivers/net/ipa/ipa_gsi.c

## Purpose
`ipa_gsi.c` adapts generic GSI callbacks to IPA endpoint behavior. It maps GSI transactions and channel accounting events back to `struct ipa_endpoint` objects and performs netdev queue byte accounting for IPA-backed network interfaces.

## Important APIs/Data Structures
The exported functions are `ipa_gsi_trans_complete()`, `ipa_gsi_trans_release()`, `ipa_gsi_channel_tx_queued()`, `ipa_gsi_channel_tx_completed()`, and `ipa_gsi_endpoint_data_empty()`. They rely on `struct gsi`, `struct gsi_trans`, `struct ipa`, and the `ipa->channel_map[]` array populated during endpoint initialization.

`ipa_gsi_endpoint_data_empty()` treats an endpoint data slot as empty when it belongs to AP EE and has no channel TLV count, matching the platform-data convention used by endpoint validation.

## Control Flow
On transaction completion and release, the GSI layer calls into this file with a `gsi_trans`. The code recovers `struct ipa` with `container_of(trans->gsi, struct ipa, gsi)`, indexes `ipa->channel_map[trans->channel_id]`, and delegates to endpoint completion/release logic. TX queued/completed notifications similarly map `channel_id` to an endpoint and call `netdev_sent_queue()` or `netdev_completed_queue()` when the endpoint has an attached network device.

## Dependencies
This file depends on `gsi_trans.h` for transaction fields, `ipa.h` for embedded GSI and channel maps, `ipa_data.h` for endpoint data shape, `ipa_endpoint.h` for endpoint callbacks, and Linux netdev queue helpers via included headers transitively.

## Integration Points
The GSI core owns hardware channel/event processing, but IPA owns SKBs/pages and netdev accounting. This adapter is the handoff point. `ipa_endpoint_init()` must populate `ipa->channel_map` before callbacks can run. `ipa_modem_start()` attaches netdevs to endpoints so queue accounting becomes active.

## Risks
The code assumes `channel_id` is valid and mapped. A missing map entry would dereference NULL in callback paths. Netdev queue accounting is byte/count based; mismatched GSI byte counts would affect BQL behavior but not directly free resources.

## Test/Build Signals
Build signals are straightforward symbol linkage with GSI and endpoint APIs. Runtime signals include correct SKB/page freeing through endpoint release callbacks, BQL-visible netdev queue progress, and absence of NULL dereferences during GSI completions.
