# Research: sources/linux/drivers/net/wireless/ath/ath12k/htc.h

## Purpose
`htc.h` defines the ath12k Host Target Communications protocol structures, message IDs, service IDs, endpoint state, credit-control data, and public HTC APIs.

## Important APIs/data structures
Important definitions include HTC header bit masks, TX/RX flags, message IDs, version IDs, connection flags, service status codes, HTC ready/connect/setup message layouts, trailer record and credit report structures, service group and service ID enums, endpoint IDs, endpoint callback ops, service connection request/response structs, `ath12k_htc_ep`, and `ath12k_htc`.

## Control flow
The header models the protocol sequence: receive target READY, connect services over EP0, map services to endpoint IDs and pipes, exchange data on connected endpoints, process trailer credit reports, and send setup complete. Endpoint callbacks define how connected services receive frames, TX completions, and credit availability.

## Dependencies
It includes kernel list/bug/skbuff/timer headers and forward-declares `struct ath12k_base`. It depends on Linux endian packed structs, GENMASK/BIT helpers, completions, and spinlocks through the included kernel environment.

## Integration points
`htc.c` implements the API. WMI, HTT, packet log, IPA, and test/raw services are represented by service IDs here. HIF maps service IDs to CE pipes during connection.

## Risks
Protocol field masks and packed layout must match firmware exactly. Endpoint count and service IDs are fixed assumptions across host and target. Credit-flow flags are per endpoint; incorrect defaults can deadlock WMI control traffic or flood non-credit-controlled services.

## Test/build signals
Compilation validates protocol structure users. Runtime signals include valid READY parsing, service response status success, correct endpoint callback dispatch, trailer credit processing, and stable control message timeouts.
