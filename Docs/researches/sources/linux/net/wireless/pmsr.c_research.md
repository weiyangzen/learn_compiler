# Research: sources/linux/net/wireless/pmsr.c

## Purpose

This file implements cfg80211/nl80211 peer measurement support, primarily Fine Timing Measurement (FTM). It parses nl80211 peer measurement requests, validates them against device capabilities, starts driver measurements, reports per-peer results to the requesting netlink port, completes requests, and aborts requests whose owner or wireless device is gone.

## Important APIs/Data Structures

- `nl80211_pmsr_start()` is the nl80211 command handler entry point for starting peer measurements.
- `cfg80211_pmsr_complete()` sends `NL80211_CMD_PEER_MEASUREMENT_COMPLETE`, removes the request from `wdev->pmsr_list`, and frees it when appropriate.
- `cfg80211_pmsr_report()` sends `NL80211_CMD_PEER_MEASUREMENT_RESULT` for one measurement result.
- `cfg80211_pmsr_wdev_down()` marks all requests orphaned and aborts them when a wireless device goes down.
- `cfg80211_release_pmsr()` marks requests for a closing netlink port and schedules cleanup work.
- `struct cfg80211_pmsr_request` owns request metadata, cookie, source MAC policy, timeout, peer array, and list node.
- `struct cfg80211_pmsr_request_peer` stores address, channel definition, AP TSF reporting, and FTM request parameters.
- `struct cfg80211_pmsr_result` carries per-peer result status, host/AP timing, final marker, and type-specific FTM result fields.

## Control Flow

Request parsing starts in `nl80211_pmsr_start()`. The function requires device PMSR capabilities and a `NL80211_ATTR_PEER_MEASUREMENTS` attribute. It locates the nested peer list, counts peers, enforces `max_peers`, allocates a flexible request, parses optional timeout and random MAC configuration, then parses each peer.

`pmsr_parse_peer()` requires peer address, channel, and request data. It reuses `info->attrs` to parse the nested channel attributes, calls `nl80211_parse_chandef()`, parses request metadata, validates AP TSF reporting support, and dispatches request data by measurement type. The only supported type in this file is `NL80211_PMSR_TYPE_FTM`, handled by `pmsr_parse_ftm()`.

`pmsr_parse_ftm()` validates bandwidth, preamble, ASAP/non-ASAP capability, burst parameters, FTMs per burst, retry count, LCI/civic location requests, trigger-based and non-trigger-based modes, BSS color, LMR feedback, and RSTA constraints. It writes normalized defaults into the zero-initialized peer request.

After parsing, `nl80211_pmsr_start()` assigns a cfg80211 cookie, records the netlink port ID, calls `rdev_start_pmsr()`, and adds the request to `wdev->pmsr_list` on success. Results are serialized by `nl80211_pmsr_send_result()` with nested nl80211 PMSR attributes, calling `nl80211_pmsr_send_ftm_res()` for FTM data. Completion and abort paths remove/free requests under `wdev->pmsr_lock` while accounting for races between driver completion and orphan cleanup.

## Dependencies

- Includes `<net/cfg80211.h>` for peer measurement, channel, and wdev structures.
- Includes `"core.h"` for cfg80211 internals, allocation helpers, cookies, and locking helpers.
- Includes `"nl80211.h"` for netlink header construction, channel parsing, random MAC parsing, and rate serialization.
- Includes `"rdev-ops.h"` for `rdev_start_pmsr()` and `rdev_abort_pmsr()`.
- Uses generic netlink/nlattr helpers such as `nla_parse_nested_deprecated()`, `nla_for_each_nested()`, `nla_put_*()`, and `genlmsg_unicast()`.

## Integration Points

- The command starts from nl80211 dispatch, with `info->user_ptr[0]` as the registered device and `info->user_ptr[1]` as the wireless device.
- Driver integration is through optional cfg80211 ops `start_pmsr` and `abort_pmsr`, wrapped in `rdev-ops.h`.
- Netlink results are sent back to `req->nl_portid`; no broadcast is used for per-request result delivery.
- `wdev->pmsr_list`, `wdev->pmsr_lock`, and `wdev->pmsr_free_wk` connect this subsystem to wireless device lifetime and netlink socket cleanup.

## Risks

- `pmsr_parse_peer()` intentionally reuses `info->attrs`; this is safe only because the original command attributes are no longer needed after top-level parsing.
- The FTM validation matrix is dense. Adding new nl80211 attributes or capability bits can create subtle compatibility or default-value regressions.
- Some unsupported optional requests set extack messages without returning immediately for LCI/civic location; readers should confirm whether this is intentional behavior or a missing error return if changing that area.
- Result messages use `NLMSG_DEFAULT_SIZE`; unusually large optional LCI/civic location payloads could fail serialization and are only rate-limited logged.
- Completion races with abort cleanup are handled by searching the live list before freeing; driver ownership rules must respect this request lifetime.

## Test/Build Signals

- Build coverage should verify PMSR structs, nl80211 enums, and rdev wrappers stay synchronized.
- Parser tests should cover missing peer fields, too many peers, unsupported preamble/bandwidth, ASAP/non-ASAP capability mismatches, trigger mode constraints, RSTA/LMR combinations, random MAC support, and AP TSF reporting.
- Runtime tests should start PMSR requests, observe cookies in extack, receive result and complete messages, close the netlink port mid-request, and bring the wdev down to exercise abort cleanup.
- Driver mock or tracing coverage around `rdev_start_pmsr()` and `rdev_abort_pmsr()` is important because driver callbacks own actual measurement execution.
