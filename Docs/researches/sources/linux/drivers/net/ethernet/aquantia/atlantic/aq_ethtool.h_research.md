# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.h

## Purpose
Declares the Atlantic ethtool operations object and shared constants used by ethtool-related implementation.

## Important APIs/Data Structures
Exports `extern const struct ethtool_ops aq_ethtool_ops;`. Defines `AQ_PRIV_FLAGS_MASK` as the supported loopback private flags mask. Defines SFF-8472 I2C addresses and offsets used for module EEPROM compatibility and diagnostic page detection.

## Control Flow
No executable flow. The header enables `aq_main.c` to attach `aq_ethtool_ops` during netdev allocation and lets `aq_ethtool.c` use common private-flag and EEPROM constants.

## Dependencies
Includes `aq_common.h`, which brings in driver-wide constants and Linux networking types.

## Integration Points
The main integration point is `ndev->ethtool_ops = &aq_ethtool_ops` in the netdev allocator. Private flags map to hardware loopback masks from `aq_hw.h`; EEPROM constants map to SFP/SFF module reads.

## Risks
Private flag mask drift can expose unsupported loopback modes or hide valid ones. EEPROM constants must remain aligned with the SFF layout used in `aq_ethtool_get_module_info` and `aq_ethtool_get_module_eeprom`.

## Test/Build Signals
Compilation of `aq_main.c` and `aq_ethtool.c` validates declarations. Runtime signals include available ethtool operations, private flag support, and correct module EEPROM reporting on fibre devices.
