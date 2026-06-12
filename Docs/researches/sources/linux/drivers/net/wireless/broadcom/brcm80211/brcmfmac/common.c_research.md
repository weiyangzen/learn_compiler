# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.c

## Purpose
Provides module-level initialization, module parameters, device settings assembly, and common firmware preinitialization commands for brcmfmac. It also contains shared logging helpers and platform-data probing.

## Important APIs/data structures
Exports `brcmf_c_set_joinpref_default`, `brcmf_c_preinit_dcmds`, `brcmf_c_set_cur_etheraddr`, `brcmf_get_module_param`, and `brcmf_release_module_param`. It owns module parameters such as `debug`, `p2pon`, `feature_disable`, `alternative_fw_path`, `fcmode`, `roamoff`, `iapp`, and SDIO `txglomsz`. `brcmf_mp_global` stores global firmware path state; per-device settings are populated in `struct brcmf_mp_device`.

## Control flow
Module init probes optional platform data, copies global firmware path policy, then registers bus backends through `brcmf_core_init`. During device attach, `brcmf_get_module_param` combines module defaults, platform data, DMI, OF, and ACPI settings. `brcmf_c_preinit_dcmds` programs or reads MAC address, fetches revision and firmware version info, downloads CLM/TxCap/calibration blobs, sets power management and join preferences, enables IF events, configures scan timing, and best-effort enables tx beamforming.

## Dependencies
Uses Linux module/platform/firmware APIs, `bus.h`, `fwil.h`, `fwil_types.h`, `tracepoint.h`, `of.h`, `firmware.h`, and `chip.h`.

## Integration points
Called from core attach and module load/unload. It bridges firmware interface commands, bus blob retrieval, platform configuration, and driver-wide feature setup.

## Risks
Preinit is order-sensitive: event masks and firmware version data must be ready before cfg80211 attach. Missing CLM is tolerated but may restrict channels. Default MAC replacement avoids conflicts but changes identity. This snapshot contains duplicated/redundant returns and duplicated function signature text that should fail normal kernel builds.

## Test/build signals
Module build validates parameters and init/exit wiring. Runtime logs include firmware/chip version, CLM status, blob download errors, and platform-data availability.
