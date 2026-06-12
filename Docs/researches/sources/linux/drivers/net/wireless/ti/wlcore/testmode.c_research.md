# Research: sources/linux/drivers/net/wireless/ti/wlcore/testmode.c

## Purpose

`testmode.c` implements cfg80211 testmode commands for wlcore. It provides a userspace diagnostic/manufacturing ABI for raw test commands, ACX interrogation/configuration, PLT mode control, FEM detection, and reading fuse-derived MAC addresses.

## Important APIs and Data Structures

- `wl1271_tm_cmd()` is the cfg80211 testmode dispatcher exported to mac80211 through `CFG80211_TESTMODE_CMD()`.
- Command IDs include `TEST`, `INTERROGATE`, `CONFIGURE`, `SET_PLT_MODE`, and `GET_MAC`; legacy unused IDs are retained to avoid ABI breakage.
- Attribute IDs include command ID, answer flag, binary data, IE ID, and PLT mode.
- `wl1271_tm_policy` validates generic netlink attributes, with binary data capped at `WL1271_TM_MAX_DATA_LENGTH` (1024 bytes).
- Helpers include `wl1271_tm_cmd_test()`, `wl1271_tm_cmd_interrogate()`, `wl1271_tm_cmd_configure()`, `wl1271_tm_cmd_set_plt_mode()`, `wl1271_tm_detect_fem()`, and `wl12xx_tm_cmd_get_mac()`.

## Control Flow

- `wl1271_tm_cmd()` parses attributes with `nla_parse_deprecated()`, requires a command ID, blocks all commands except `SET_PLT_MODE` while in `PLT_CHIP_AWAKE`, and dispatches by command ID.
- `TEST` validates binary command length, requires the device to be on, wakes it with runtime PM, calls `wl1271_cmd_test()`, and optionally returns the mutated command buffer as a testmode reply.
- `INTERROGATE` requires an IE ID, allocates a command buffer, wakes the device, calls `wl1271_cmd_interrogate()`, and returns the command data.
- `CONFIGURE` requires IE ID and data, checks max command size, and calls `wl1271_cmd_configure()` under the driver mutex.
- `SET_PLT_MODE` maps PLT_OFF to `wl1271_plt_stop()`, PLT_ON/PLT_CHIP_AWAKE to `wl1271_plt_start()`, and PLT_FEM_DETECT to a detect helper that starts PLT, replies with `wl->fem_manuf`, and always stops PLT.
- `GET_MAC` requires PLT mode and nonzero fuse addresses, then returns a six-byte MAC derived from fuse OUI/NIC fields.

## Dependencies

- cfg80211 testmode and generic netlink APIs: `cfg80211_testmode_alloc_reply_skb()`, `cfg80211_testmode_reply()`, `nla_parse_deprecated()`, `nla_put()`.
- Runtime PM for commands that access active firmware.
- wlcore firmware command helpers: `wl1271_cmd_test()`, `wl1271_cmd_interrogate()`, `wl1271_cmd_configure()`, `wl1271_plt_start()`, and `wl1271_plt_stop()`.
- Shared driver state: `wl->state`, `wl->plt`, `wl->plt_mode`, `wl->fem_manuf`, `wl->fuse_oui_addr`, and `wl->fuse_nic_addr`.

## Integration Points

- `main.c` exposes `wl1271_tm_cmd()` through the `wl1271_ops` testmode callback.
- PLT helpers in `main.c` handle firmware boot/power sequencing for test and calibration modes.
- Manufacturing/calibration userspace tools communicate with this ABI through cfg80211 testmode netlink.

## Risks

- This file is a userspace ABI; command and attribute numeric values must remain stable, including unused placeholders.
- Several commands pass user-provided binary data to firmware commands after only size/presence validation; firmware command structure compatibility is assumed.
- `CONFIGURE` does not explicitly check `wl->state` or runtime PM unlike `TEST` and `INTERROGATE`; safety depends on lower command handling and caller mode.
- PLT mode gates can surprise callers: most commands are rejected in `PLT_CHIP_AWAKE`.
- Reply allocation sizes must account for netlink attribute overhead; incorrect sizing returns `-EMSGSIZE`.

## Test and Build Signals

- Build signals require cfg80211 testmode support, genetlink, runtime PM, and command structure definitions.
- Runtime signals include successful PLT start/stop, raw test command reply, ACX interrogate/configure, FEM detect reply, GET_MAC in PLT mode, and correct `-EINVAL`/`-EOPNOTSUPP` behavior for malformed or unsupported commands.
