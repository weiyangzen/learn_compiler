# Research: sources/linux/drivers/net/wireless/ath/ath10k/wmi-ops.h

## Purpose

`wmi-ops.h` defines the polymorphic WMI operation table for ath10k firmware interfaces and provides inline wrapper functions used by the rest of the driver. It lets shared driver code call version-specific WMI implementations through `ar->wmi.ops`, while centralizing unsupported-operation handling, command skb generation, command ID selection, and submission through `ath10k_wmi_cmd_send()`.

## Important APIs/Data Structures

- `struct wmi_ops` is the core dispatch table. It contains event receive hooks, service bitmap mapping hooks, event pull parsers, command skb generators, cleanup helpers, feature translators, and stats formatting hooks.
- `ath10k_wmi_cmd_send()` is declared as the common command submission path for generated WMI skbs.
- Inline `ath10k_wmi_pull_*()` helpers call version-specific event parsers and return `-EOPNOTSUPP` when a parser is absent.
- Inline command helpers such as `ath10k_wmi_start_scan()`, `ath10k_wmi_vdev_create()`, `ath10k_wmi_peer_assoc()`, `ath10k_wmi_wow_enable()`, and many others call a `gen_*` operation, test `IS_ERR(skb)`, and submit with the corresponding `ar->wmi.cmd` command ID.
- Some wrappers perform small translations, such as `ath10k_wmi_scan_prob_req_oui()` deriving a probe-request OUI from a MAC address and `ath10k_wmi_vdev_start()`/`ath10k_wmi_vdev_restart()` passing different restart flags and command IDs.

## Control Flow

For inbound WMI, common code calls wrappers such as `ath10k_wmi_rx()` or `ath10k_wmi_pull_scan()`. These wrappers validate that the operation pointer exists, then delegate to the active WMI implementation. `ath10k_wmi_rx()` warns once if the RX hook is missing because inbound WMI without a receiver is a serious configuration error.

For outbound WMI, callers invoke an inline helper with typed arguments. The helper checks for the required `gen_*` operation, asks that implementation to allocate and fill an skb, propagates encoded errors via `PTR_ERR()`, and sends the skb with a command ID from `ar->wmi.cmd`. Most helpers use `ath10k_wmi_cmd_send()`, while beacon DMA uses `ath10k_wmi_cmd_send_nowait()` and frees the skb itself on submission failure.

The file also handles special ownership cases. `ath10k_wmi_mgmt_tx()` marks management TX as ACKed and reports status because it notes there is no ACK event for that path. `ath10k_wmi_mgmt_tx_send()` delegates to WMI-specific descriptor allocation and requires a matching cleanup hook for pending management TX bookkeeping.

## Dependencies

This header depends on WMI argument/result structures declared elsewhere, `struct ath10k`, `struct sk_buff`, mac80211 types such as `ieee80211_tx_info`, skb control-block access, error-pointer helpers, Linux error codes, and ath10k WMI command maps in `ar->wmi.cmd`. It assumes the active WMI implementation has populated `ar->wmi.ops` and related maps before wrappers are called.

## Integration Points

- Version-specific WMI implementations, including the TLV implementation in `wmi-tlv.c`, fill `struct wmi_ops`.
- Shared ath10k MAC/core/HTC paths call these wrappers instead of directly constructing version-specific WMI messages.
- `ar->wmi.cmd`, `ar->wmi.vdev_param`, `ar->wmi.pdev_param`, and related maps are paired with this operations table by attach functions such as `ath10k_wmi_tlv_attach()`.
- Command submission integrates with the lower WMI/HTC transport through `ath10k_wmi_cmd_send()` and `ath10k_wmi_cmd_send_nowait()`.

## Risks

- Operation absence is generally reported as `-EOPNOTSUPP`, but a few wrappers assume a generator exists. For example, `ath10k_wmi_vdev_wmm_conf()` calls `gen_vdev_wmm_conf` without a null check, and `ath10k_wmi_gpio_output()` checks `gen_gpio_config` but then calls `gen_gpio_output`, which can hide a missing output hook.
- Generated skbs are not consistently freed if `ath10k_wmi_cmd_send()` fails; ownership likely belongs to the command-send path in this codebase, but wrappers that differ from that convention need careful review.
- The header is large and inline-heavy, so behavior changes can affect many call sites at compile time.
- The command ID map and operation table must stay synchronized. A generator paired with an unsupported or wrong command ID can compile but fail at firmware runtime.
- Management TX has explicit FIXME notes around ACK/status behavior, indicating imperfect semantics.

## Test/Build Signals

- Compile coverage should instantiate each wrapper through drivers using several WMI operation tables, especially TLV and non-TLV variants.
- Static analysis should flag null-operation asymmetries, command ID mismatches, and error paths that may leak skbs if ownership expectations change.
- Runtime signals include `-EOPNOTSUPP` from unsupported firmware features, successful command submission traces, and WMI event parsing through the selected operation table.
- Feature tests should exercise scan, vdev lifecycle, peer lifecycle, key install, management TX, WoW, stats, TDLS, spectral scan, GPIO wrappers, and unsupported command behavior.
