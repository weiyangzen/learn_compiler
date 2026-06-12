# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/init.c

## Purpose
`init.c` initializes firmware runtime state and provides small runtime setup helpers for suspend/resume, SoC latency configuration, and RX queue DMA configuration.

## Important APIs/data structures
- `iwl_fw_runtime_init()` initializes `struct iwl_fw_runtime`.
- `iwl_fw_runtime_suspend()` and `iwl_fw_runtime_resume()` emit INI debug time points and manage timestamp markers.
- `iwl_set_soc_latency()` sends `SOC_CONFIGURATION_CMD`.
- `iwl_configure_rxq()` sends `RFH_QUEUE_CONFIG_CMD` for non-default RX queues.

## Control flow
Runtime init zeroes the object, stores transport/firmware/device/op callbacks/sanitizer pointers, sets dump config invalid, initializes each delayed dump worker with its index and `iwl_fw_error_dump_wk()`, and registers debugfs entries.

Suspend synchronously records the host-D3-start time point and suspends timestamp work. Resume records the host-D3-end time point and resumes timestamp work. SoC latency builds flags based on integrated/discrete configuration, LTR delay, low-latency crystal support, and command version, then sends the command. RX queue configuration skips single-queue and pre-22000 devices, otherwise queries DMA addresses for each non-default queue and sends them to firmware.

## Dependencies
- Runtime/debug APIs from `runtime.h`, `dbg.h`, and `debugfs.h`.
- Firmware command groups for system and datapath configuration.
- Transport callbacks for command sending and RX queue DMA data.

## Integration points
- Establishes dump workers later used by `dbg.c`.
- Debugfs registration links runtime state to developer controls.
- Command version lookup from `img.c` gates low-latency SoC flag use.
- Op-mode code calls these helpers during device bring-up and power transitions.

## Risks
- `iwl_fw_runtime_init()` fully clears `fwrt`; callers must not expect preserved state.
- SoC latency flags rely on compile-time `BUILD_BUG_ON()` equivalence between config and firmware enum values.
- RX queue configuration allocates a variable-sized command and must free it on all error paths.
- Suspend assumes an appropriate caller lock as documented.

## Test/build signals
- Bring-up logs should not report "Failed to set soc latency" or "Failed to configure RX queues".
- Test single queue, multi-queue, pre-22000, 22000+, integrated, and discrete configurations.
- Suspend/resume debug tests should observe correct INI time points and timestamp marker behavior.
