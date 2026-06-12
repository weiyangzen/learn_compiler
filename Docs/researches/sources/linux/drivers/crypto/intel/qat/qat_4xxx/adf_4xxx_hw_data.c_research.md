# Research: sources/linux/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.c

## Purpose
This file is the main hw-data description for the 4xxx gen4 family. It derives enabled AEs from fuse bits, computes capabilities from both fuse state and configured services, chooses firmware-object layouts for multiple service combinations, initializes RL data, and fills a large gen4-specific `adf_hw_device_data` callback table.

## Important APIs/Data Structures
Important data structures are the `adf_fw_config` tables for each service mix, the family `adf_hw_device_class`, the thread-to-arbiter map built through gen4 helpers, and the `adf_hw_device_data` callback slots populated in `adf_init_hw_data_4xxx()`. Key APIs include `get_accel_cap()`, `get_fw_config()`, `uof_get_name*()`, `get_ena_thd_mask*()`, and `adf_gen4_set_err_mask()`.

## Control Flow
The main control flow happens through `adf_init_hw_data_4xxx()`: it sets static resource counts, installs gen4 helper callbacks, selects firmware names and thread-enable policy based on PCI device ID, initializes RAS/TL/VF-migration/RL data, and exposes UOF helper callbacks used later by the common firmware loader. During runtime, common code repeatedly calls back into this table for capabilities, firmware object naming, PM, ring-pair reset, and bank save/restore.

## Dependencies
It depends on common admin, bank-state, config, clock, firmware-config, timer, and driver-core helpers, plus many gen4-specific helpers for config, CSR, PF/VF, PM, RAS, TL, and VF migration.

## Integration Points
It is the real policy engine for gen4 family behavior. The family PCI driver is thin because this file decides how services map to firmware objects, which capabilities are advertised, and which optional common subsystems are enabled.

## Risks
The biggest risks are misalignment between service policy and firmware layout, and omissions in the large callback table. Capability reporting, RL, PM, or fault handling can all change if a single callback or mask is wrong.

## Test/Build Signals
Signals include several compile-time `static_assert()` checks on firmware-config array shapes, successful firmware loading through the exported UOF callbacks, and clean runtime capability reporting. There are no standalone tests.
