# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/thermal.h

## Purpose
`thermal.h` declares MLD thermal handling entry points and, when thermal support is enabled, the cooling-device state structure and cTDP configuration API.

## Important APIs/Data Structures
Under `CONFIG_THERMAL`, `struct iwl_mld_cooling_device` stores current cooling state and a `thermal_cooling_device` pointer, and `iwl_mld_config_ctdp()` is declared. Always-declared functions handle temperature notifications, CT kill notifications, temperature-threshold configuration, thermal initialization, and thermal exit.

## Control Flow
The header defines the interface used by op-mode startup/shutdown and firmware notification dispatch. Initialization prepares thermal work and optional thermal devices; notification handlers react to firmware; exit tears down work and thermal registrations.

## Dependencies
It includes `iwl-trans.h` for cTDP operation types and forward-declares `struct iwl_mld`. With `CONFIG_THERMAL`, it includes Linux thermal core declarations.

## Integration Points
Consumers include this header from the MLD core to initialize thermal support and from notification dispatch to route PHY temperature and CT kill messages.

## Risks
The conditional cTDP declaration means callers must guard direct cTDP usage with `CONFIG_THERMAL`. The always-declared threshold function behaves differently depending on thermal-zone availability.

## Test/Build Signals
Compile coverage in both thermal and non-thermal configurations is the primary signal. Runtime validation comes from firmware notification delivery and thermal core registration.
