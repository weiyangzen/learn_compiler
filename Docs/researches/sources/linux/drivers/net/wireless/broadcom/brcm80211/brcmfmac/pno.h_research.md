# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.h

## Purpose
`pno.h` declares the public scheduled-scan/PNO interface used by brcmfmac cfg80211 code and result handling paths.

## Important APIs/Data Structures
- Constants define scan completion status, maximum PFN count, and supported scheduled scan period bounds.
- `struct brcmf_pno_info` is forward-declared as an opaque module state object.
- Declared APIs cover start/stop, attach/detach, wiphy capability publication, bucket-to-request lookup, and net-info-to-bucket bitmap lookup.

## Control Flow
The header has no executable flow. Its function declarations imply the lifecycle: attach PNO state to cfg80211 context, advertise wiphy limits, start and stop scheduled scans as cfg80211 requests arrive, use lookup helpers when firmware reports scheduled scan results, then detach when cfg80211 state is destroyed.

## Dependencies
The declarations depend on brcmfmac types such as `struct brcmf_if`, `struct brcmf_cfg80211_info`, and firmware result type `struct brcmf_pno_net_info_le`, plus cfg80211 types `struct cfg80211_sched_scan_request` and `struct wiphy`.

## Integration Points
- Included by cfg80211-facing brcmfmac code to route scheduled scan operations into `pno.c`.
- Included by `pno.c` for self-consistency between declarations and definitions.
- The bucket helpers integrate firmware scan indication handling with cfg80211 request IDs.

## Risks
The opaque state pointer protects implementation details but requires correct attach before use. The period constants must stay compatible with firmware capabilities and cfg80211 capability reporting.

## Test/Build Signals
Compilation verifies all referenced cfg80211 and firmware result types are visible where this header is included. Runtime validation comes from scheduled scan start/stop and firmware result mapping paths.
