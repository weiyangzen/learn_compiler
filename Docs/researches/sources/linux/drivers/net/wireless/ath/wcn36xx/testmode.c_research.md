# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/testmode.c

## Purpose
`testmode.c` implements the WCN36XX cfg80211 testmode command handler when `CONFIG_NL80211_TESTMODE` is enabled. Its main supported command is PTT/factory-test message forwarding to firmware, with a local shortcut for build-release-number queries.

## Important APIs and Data Structures
- `wcn36xx_tm_policy` validates netlink attributes: `WCN36XX_TM_ATTR_CMD` as `NLA_U16` and `WCN36XX_TM_ATTR_DATA` as bounded binary data.
- `struct build_release_number` is the response payload synthesized for `MSG_GET_BUILD_RELEASE_NUMBER`.
- `wcn36xx_tm_cmd()` is the cfg80211 testmode entry point.
- `wcn36xx_tm_cmd_ptt()` handles `WCN36XX_TM_CMD_PTT`, interprets the binary data as `struct ftm_rsp_msg`, forwards non-local commands through `wcn36xx_smd_process_ptt_msg()`, and returns a testmode reply skb.

## Control Flow
- `wcn36xx_tm_cmd()` parses the incoming netlink payload with `nla_parse_deprecated()`, requires `WCN36XX_TM_ATTR_CMD`, rejects unsupported commands with `-EOPNOTSUPP`, and dispatches PTT requests.
- `wcn36xx_tm_cmd_ptt()` requires a data attribute, reads the FTM message header, and logs the request.
- If `msg_id` is `MSG_GET_BUILD_RELEASE_NUMBER`, it writes firmware version fields from `struct wcn36xx` into the response body and returns the original message as the response.
- Otherwise it calls `wcn36xx_smd_process_ptt_msg()` with `msg_body_length`; if firmware does not return a response buffer, it echoes the request with response status.
- The reply is emitted through `cfg80211_testmode_alloc_reply_skb()`, `nla_put()`, and `cfg80211_testmode_reply()`.

## Dependencies
- Linux netlink/cfg80211 testmode APIs and firmware headers.
- WCN36XX private state from `wcn36xx.h`.
- Testmode ABI from `testmode.h` and `testmode_i.h`.
- SMD PTT transport from `smd.h`.

## Integration Points
- Exposed to userspace through nl80211 testmode only when the kernel config enables it.
- Uses `wcn->hw->wiphy` to allocate the reply skb.
- Relies on SMD/HAL firmware PTT processing for all commands except the local build-release-number query.

## Risks
- The incoming binary payload is cast to `struct ftm_rsp_msg`; the code does not deeply validate that `buf_len` covers all fields implied by `msg_body_length`.
- Reply allocation and dumping use `msg_body_length`, so malformed lengths can cause incorrect reply sizing or logging.
- PTT responses are allocated by `smd.c` and freed here only when the response pointer differs from the request pointer; ownership assumptions must stay aligned.
- This is a privileged diagnostic path, but it still exposes firmware command forwarding and should remain tightly gated by testmode configuration.

## Test and Build Signals
- Build coverage requires `CONFIG_NL80211_TESTMODE`; otherwise the public entry point is an inline stub from `testmode.h`.
- Compile failures are likely if nl80211 testmode signatures or netlink policy APIs change.
- Runtime signals include successful local build-release-number response, successful firmware PTT command round trip, and correct error returns for missing data, missing command, and unsupported command IDs.
