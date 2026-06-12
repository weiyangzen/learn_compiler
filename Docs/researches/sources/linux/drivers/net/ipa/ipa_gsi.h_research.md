# Research: sources/linux/drivers/net/ipa/ipa_gsi.h

## Purpose
`ipa_gsi.h` declares the IPA-facing callbacks that the GSI layer uses to notify IPA about transaction lifecycle and TX channel accounting events. It also declares a small endpoint-data helper used by endpoint validation.

## Important APIs/Data Structures
The interface consists of transaction callbacks `ipa_gsi_trans_complete()` and `ipa_gsi_trans_release()`, channel accounting callbacks `ipa_gsi_channel_tx_queued()` and `ipa_gsi_channel_tx_completed()`, and `ipa_gsi_endpoint_data_empty()`. It forward-declares `struct gsi`, `struct gsi_trans`, and `struct ipa_gsi_endpoint_data`.

## Control Flow
GSI invokes the completion callback when hardware reports transaction completion and invokes release when transaction resources are about to be freed. Queue callbacks are invoked when TX transactions are queued to hardware and when hardware reports completion, allowing IPA to update the Linux netdev transmit queue.

## Dependencies
The header only includes Linux integer types and relies on forward declarations to avoid including full GSI, IPA, and endpoint data definitions. Implementations require endpoint and IPA internals.

## Integration Points
This header is consumed by the GSI implementation and `ipa_endpoint.c`/`ipa_main.c` paths that need endpoint-data emptiness checks. It defines the stable boundary between generic GSI channel management and IPA packet/resource ownership.

## Risks
Callback users must ensure GSI channel IDs map to initialized IPA endpoints. The API does not carry explicit endpoint pointers, so correctness depends on `ipa->channel_map` setup.

## Test/Build Signals
Compile/link signals verify that GSI and IPA agree on callback prototypes. Runtime signals are visible through normal TX/RX completions and netdev queue accounting.
