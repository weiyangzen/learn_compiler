# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/quota.c

## Purpose
This file computes and uploads firmware time-quota allocations for active PHY bindings. It divides the firmware scheduling session across associated station, active AP/IBSS, and monitor contexts, with special handling for low-latency bindings and debugfs minimum quota overrides.

## Important APIs/Data Structures
The public entry point is `iwl_mvm_update_quotas`. The internal iterator state is `struct iwl_mvm_quota_iterator_data`, containing per-binding interface counts, PHY colors, low-latency flags, optional debugfs minimums, a low-latency binding count, and a disabled vif to exclude.

Firmware command data is built as `struct iwl_time_quota_cmd` with per-binding `struct iwl_time_quota_data` entries accessed through `iwl_mvm_quota_cmd_get_quota`. Constants `QUOTA_100` and `QUOTA_LOWLAT_MIN` define full-session quota and the minimum low-latency reservation.

## Control Flow
`iwl_mvm_update_quotas` exits early when firmware supports dynamic quota or when hardware restart is active. Otherwise it iterates active interfaces, skipping a passed disabled vif and interfaces without a PHY context. The iterator accepts only associated station vifs, active AP/IBSS vifs, active monitor vifs, and rejects P2P devices. It records the PHY context ID as the binding ID, validates colors, counts active interfaces, tracks low-latency bindings, and records debugfs minimum quota where enabled.

The command starts with all quota entries invalid. If exactly one low-latency binding exists and other non-low-latency interfaces are active, the function reserves `QUOTA_LOWLAT_MIN` for that binding and divides the remainder among the others. Otherwise it splits quota evenly across all active interfaces. Each active binding receives an ID/color and quota proportional to the number of active interfaces on that binding, subject to debugfs minimum overrides. Any remainder is added to the first nonzero quota entry.

Before sending, the new command is compared with `mvm->last_quota_cmd`. It sends only if ID/color, max duration, or quota differs beyond `IWL_MVM_QUOTA_THRESHOLD`, unless `force_update` is true. On successful send, it caches the command.

## Dependencies
The file depends on mac80211 active-interface iteration, MVM vif and PHY context state, low-latency helpers, firmware capability checks, `TIME_QUOTA_CMD`, command-size helpers in `mvm.h`, endian arithmetic, debugfs optional fields, and `mvm->mutex`.

## Integration Points
Interface activation, deactivation, channel binding, low-latency changes, and power/session scheduling paths call `iwl_mvm_update_quotas`. `phy-ctxt.c` maintains the PHY context IDs and colors consumed here. Low-latency state comes from fields and helpers declared in `mvm.h`.

## Risks
The code assumes `NUM_PHY_CTX <= MAX_BINDINGS` and currently `MAX_BINDINGS == 4`; firmware layout changes require revisiting build assertions and initialization. Quota is counted per active interface but emitted per binding, so multiple interfaces on one binding receive a larger aggregate quota. Debugfs minimum overrides can produce values above normal proportional allocations, with only a warning for quotas above 100 percent. Avoiding small updates protects firmware state, but thresholding can delay intended small quota changes.

## Test/Build Signals
Tests should cover zero active interfaces, one station, AP/IBSS/monitor active states, disabled-vif exclusion, invalid or missing PHY contexts, one low-latency binding with and without other bindings, multiple low-latency bindings, remainder distribution, debugfs minimums, force update, no-send threshold behavior, dynamic-quota firmware early exit, and hardware-restart early exit.
