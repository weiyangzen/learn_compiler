# Research: sources/linux/drivers/crypto/intel/qat/qat_6xxx/adf_6xxx_hw_data.c

## Purpose
This file is the most feature-rich family hw-data source in the subset. It validates service combinations, assigns ring pairs to services, builds per-engine thread-to-arbiter masks, reports capabilities from fuse and service state, powers the device up through PM CSRs, programs virtual channels, supports ring-pair reset and anti-rollback, builds compression context blocks, and fills the gen6 `adf_hw_device_data` table.

## Important APIs/Data Structures
Important structures are `adf_ring_config`, the standard and wireless `adf_fw_config` arrays, the per-service thread-mask arrays, `adf_rl_hw_data`, and the family `adf_hw_device_class`. Key APIs include `get_rp_config()`, `get_ring_to_svc_map()`, `get_accel_cap*()`, `adf_init_device()`, `enable_pm()`, `ring_pair_reset()`, `build_comp_block()`, and `adf_init_hw_data_6xxx()`.

## Control Flow
The control flow begins in `adf_init_hw_data_6xxx()`, which installs the callback table and sub-ops blocks. After that, common runtime code calls back into this file for capability discovery, service-map generation, interrupt enabling, PM startup, VC setup after reset, firmware object naming, RL configuration, anti-rollback state, and compression-context construction. Several paths are configuration-sensitive because they depend on the parsed `ServicesEnabled` mask and wireless-SKU classification.

## Dependencies
It depends on common admin, bank-state, config/service parsing, clock, timer, and driver-core helpers, plus gen6 PM, RAS, shared-hardware, and compression request definitions.

## Integration Points
It is the policy core for 6xxx family behavior. The family probe code mostly allocates resources and calls into this callback table; this file decides how services, firmware, PM, RL, VC programming, and reset behavior actually work.

## Risks
The main risks are configuration-sensitive behavior and low-level sequencing. A service-mask mistake changes ring maps, firmware objects, and capability masks at once, while PM/VC/reset register programming mistakes can break startup or recovery in subtle ways.

## Test/Build Signals
Signals are successful service validation, PM power-up, VC programming, firmware loading, ring-pair reset, and compression-block generation. There are no dedicated tests in the file.
