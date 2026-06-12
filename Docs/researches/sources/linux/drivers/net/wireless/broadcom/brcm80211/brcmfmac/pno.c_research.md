# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.c

## Purpose
`pno.c` implements preferred network offload and scheduled scan support for brcmfmac cfg80211 integration. It translates Linux `cfg80211_sched_scan_request` objects into firmware `pfn`, `pfn_cfg`, `pfn_gscan_cfg`, `pfn_add`, `pfn_add_bssid`, and `pfn_macaddr` iovar programming.

## Important APIs/Data Structures
- `struct brcmf_pno_info` stores up to `BRCMF_PNO_MAX_BUCKETS` active scheduled scan requests and protects the array with `req_lock`.
- Public entry points are `brcmf_pno_start_sched_scan()`, `brcmf_pno_stop_sched_scan()`, `brcmf_pno_attach()`, `brcmf_pno_detach()`, `brcmf_pno_wiphy_params()`, `brcmf_pno_find_reqid_by_bucket()`, and `brcmf_pno_get_bucket_map()`.
- Firmware-facing structures from `fwil_types.h` include `brcmf_pno_param_le`, `brcmf_pno_config_le`, `brcmf_gscan_config`, `brcmf_gscan_bucket_config`, `brcmf_pno_net_param_le`, `brcmf_pno_bssid_le`, and `brcmf_pno_macaddr_le`.

## Control Flow
`brcmf_pno_start_sched_scan()` stores a cfg80211 request, rebuilds firmware scan configuration for all active requests, and rolls back the new request if programming fails. Rebuild starts with `brcmf_pno_prep_fwconfig()`, which computes a base scan period using `gcd()` across request scan plan intervals, clamps it to the minimum period, merges channel lists into a single PNO channel config, and assigns one gscan bucket per request.

`brcmf_pno_config_sched_scans()` clears existing firmware PNO state, configures base PNO parameters, sends channel config, builds and sends `pfn_gscan_cfg`, optionally configures a randomized MAC address, adds all SSID/BSSID match sets, and finally enables PNO with `pfn=1`. `brcmf_pno_stop_sched_scan()` removes the request, clears firmware state, and reprograms remaining requests if any remain.

Result mapping helpers run under `req_lock`: `brcmf_pno_find_reqid_by_bucket()` maps firmware bucket index to request id, while `brcmf_pno_get_bucket_map()` compares firmware net info against request match sets to return a bitmap of matching buckets.

## Dependencies
The file uses Linux networking, `cfg80211`, mutexes, random MAC generation, and `gcd()`. Internal dependencies are `core.h`, `debug.h`, `fwil.h`, `fwil_types.h`, `cfg80211.h`, and `pno.h`. Firmware communication is through `brcmf_fil_iovar_*` helpers.

## Integration Points
- Attached to `struct brcmf_cfg80211_info` as `cfg->pno`.
- Called by cfg80211 scheduled scan start/stop paths.
- Reports device scheduled scan limits through `brcmf_pno_wiphy_params()`.
- Uses firmware iovar configuration, so it depends on the active bus/protocol control path already being operational.

## Risks
- Request storage checks `pi->n_reqs` before taking the mutex, so callers must avoid racing independent start requests or rely on higher-level serialization.
- Firmware state is rebuilt globally for every start/stop; partial failures require rollback and may temporarily clear existing PNO state.
- Channel aggregation can hit `BRCMF_NUMCHANNELS`, producing `-ENOSPC`.
- Random MAC configuration picks the first request with `NL80211_SCAN_FLAG_RANDOM_ADDR`; mixed requests may not get per-request randomization semantics.
- String comparison for SSIDs uses the provided length and assumes cfg80211 SSID buffers are valid for that length.

## Test/Build Signals
- Build depends on cfg80211 scheduled scan structures and firmware type definitions matching the iovar payload layout.
- Runtime success is visible when `pfn_set`, `pfn_cfg`, `pfn_gscan_cfg`, `pfn_add`, optional `pfn_add_bssid`/`pfn_macaddr`, and final `pfn=1` all succeed.
- Failure logs include "pfn_set failed", "pfn_macaddr failed", "adding failed", and cleanup failures from `pfnclear`.
