# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-op-mode.h

## Purpose
`iwl-op-mode.h` defines the operational-mode abstraction between the iwlwifi driver/transport layers and higher mac80211/firmware-policy implementations. It lets the driver select an op-mode based on firmware capabilities while the transport calls back into op-mode without knowing mac80211 details.

## Important APIs/Data Structures
- `enum iwl_fw_error_type` identifies firmware and reset error sources.
- `enum iwl_fw_error_context` and `struct iwl_fw_error_dump_mode` describe dump context and abort semantics during reset/stop races.
- `struct iwl_op_mode_ops` is the vtable for start/stop, RX, queue flow control, RF-kill, skb freeing, errors, dumps, software reset, NIC configuration, WiMAX activity, debug timepoints, power-off notification, and dump collection.
- `struct iwl_op_mode` embeds the ops pointer and an aligned flexible private area.
- Inline wrappers enforce sleep context where needed and guard optional callbacks.

## Control Flow
The driver registers op-mode implementations with `iwl_opmode_register()`, selects one during firmware load, and starts it with `ops->start()`. The transport later calls inline wrappers for RX, queue full/not-full, errors, reset, and lifecycle notifications. Stop flows call `iwl_op_mode_stop()` and must release op-mode resources.

## Dependencies
It depends on Linux netdevice/debugfs declarations, iwl debug TLV types, transport/RX buffer forward declarations, and firmware/config forward declarations.

## Integration Points
This is the primary integration contract between transport and mac80211-facing code. Transport reset logic in `iwl-trans.c` uses error dump and software reset callbacks. RX paths deliver command/data notifications through `rx()` or `rx_rss()`. Queue flow control callbacks let op-mode stop or resume mac80211 queues.

## Risks
The ops comments define context constraints; violating atomic/sleeping expectations can deadlock or sleep in interrupt context. `rx_rss` is optional only when multi-queue hardware is impossible; missing it on MQ hardware would crash. Reset/dump context must be checked carefully to avoid duplicate dumps or lock inversion during stop.

## Test/Build Signals
Build coverage includes op-mode implementations and transport callbacks. Runtime signals include successful op-mode registration/start/stop, RX delivery, queue flow-control behavior, RF-kill handling, and firmware error dumps without reset deadlocks.
