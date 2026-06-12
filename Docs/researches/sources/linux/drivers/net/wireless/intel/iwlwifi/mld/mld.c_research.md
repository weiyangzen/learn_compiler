# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/mld.c

## Purpose
This file is the MLD op-mode entry point. It registers the `iwlmld` op mode module, constructs core driver state, configures firmware runtime and transport command metadata, starts/stops the op mode, handles transport callbacks such as queue-full/rfkill/NIC error/free skb, and exposes command-name tables for debug and KUnit.

## Important APIs/data structures
- `iwl_mld_init()`/`iwl_mld_exit()` register and deregister the op mode.
- `iwl_construct_mld()` initializes core `struct iwl_mld` fields, notification waits, async handler work, TXQ allocation work, and RX queue sync waitqueue.
- `iwl_mld_groups[]` maps firmware command groups to sorted command-name arrays for debug/transport use.
- `iwl_op_mode_mld_start()` allocates `ieee80211_hw`, constructs MLD state, initializes firmware runtime, reads BIOS/UEFI tables, loads firmware to read NVM, initializes LED/scan/low-latency/hw registration/thermal/PTP/debugfs, and returns the op-mode handle.
- `iwl_op_mode_mld_stop()` unwinds registration and frees runtime allocations.
- `static const struct iwl_op_mode_ops iwl_mld_ops` wires transport/op-mode callbacks.

## Control flow
Module init registers `"iwlmld"`. Op-mode start allocates mac80211 hardware with room for `struct iwl_op_mode` and `struct iwl_mld`, sets `op_mode->ops`, initializes runtime/transport, locks RTNL and wiphy to load firmware up to NVM read, drains async notifications, stops firmware, then continues with host-side object initialization and `iwl_mld_register_hw()`. Error paths unwind in reverse order.

Transport configuration sets BIOS/UEFI state, RX buffer size, command group tables, queue allocation command version, SKB driver-data offset, no-reclaim commands, RX MPDU command metadata, wide-command headers, and enters op mode. Stop removes PTP/LED/thermal, stops low latency and time sync under wiphy lock, unregisters mac80211 hardware, frees fw runtime and allocated buffers, leaves transport op mode, and frees hardware.

Error handling marks restart state, aborts scans, collects dumps when appropriate, reads the recovery buffer, and triggers mac80211 restart if firmware/runtime policy allows. Queue-full callbacks map firmware queues back to mac80211 TXQs and either stop/wake all queues for internal queues or mark per-TXQ full state and resume pending TX.

## Dependencies
This file depends on all major MLD subsystems through includes: firmware, mac80211 registration, LED, scan, TX, STA, regulatory, thermal, low-latency, notification handling, hcmd, PTP, and time sync. It uses transport APIs, firmware runtime/debug APIs, BIOS/UEFI helpers, mac80211 allocation/registration, module infrastructure, RTNL, and wiphy locking.

## Integration points
`mac80211.c` supplies `iwl_mld_hw_ops` and `iwl_mld_register_hw()`. `fw.c` supplies firmware load/stop. `low_latency.c`, `led.c`, and other subsystems are initialized/freed here. `hcmd.h` is used by firmware runtime host-command sending. Transport calls back into `iwl_mld_ops` for RX, queue state, rfkill, NIC error, reset, dump, and power-off events.

## Risks
The start error path is long and must unwind only initialized resources. Firmware is intentionally loaded once before registration to obtain NVM data, then stopped; notification workers must be flushed before that stop. Command-name arrays must remain sorted as comments require because lookup uses binary search. Restart state is shared between NIC error, software reset, firmware start, and mac80211 reconfiguration, so flag mismanagement can cause missed or repeated recovery.

## Test/build signals
Build signals include module registration, command-group table exports for KUnit, and callback signatures matching `struct iwl_op_mode_ops`. Runtime signals include successful op-mode registration, NVM read during start, clean fallback after firmware load retries, successful hardware registration, clean op-mode stop without leaks, queue-full recovery behavior, rfkill state propagation, NIC error restart, and user-triggered dump time points.
