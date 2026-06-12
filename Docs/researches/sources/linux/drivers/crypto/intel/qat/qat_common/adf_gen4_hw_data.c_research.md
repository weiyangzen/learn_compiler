# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_data.c

## Purpose
This file is the main generation-4 hardware support layer above raw CSR access. It covers BAR/topology metadata, power-up and interrupt enabling, watchdog programming, MSI-X routing defaults, ring reset/drain helpers, thread-to-arbiter and ring-to-service mapping, compression request-template generation, and rate-limiting slice accounting.

## Important APIs/Data Structures
- Topology/BAR helpers: `adf_gen4_get_accel_mask()`, `adf_gen4_get_num_accels()`, `adf_gen4_get_num_aes()`, `adf_gen4_get_misc_bar_id()`, `adf_gen4_get_etr_bar_id()`, `adf_gen4_get_sram_bar_id()`, `adf_gen4_get_sku()`.
- Metadata/setup helpers: `adf_gen4_get_arb_info()`, `adf_gen4_get_admin_info()`, `adf_gen4_get_heartbeat_clock()`, `adf_gen4_enable_error_correction()`, `adf_gen4_enable_ints()`, `adf_gen4_init_device()`, `adf_gen4_set_msix_default_rttable()`.
- Ring-management helpers: `adf_gen4_ring_pair_reset()`, `adf_gen4_bank_quiesce_coal_timer()`, `adf_gen4_bank_drain_start()`, `adf_gen4_bank_drain_finish()`.
- Service mapping helpers: `adf_gen4_services_supported()`, `adf_gen4_init_thd2arb_map()`, `adf_gen4_get_ring_to_svc_map()`.
- Compression helpers: `adf_gen4_init_dc_ops()` with `QAT_DEFLATE` and `QAT_LZ4S` support.
- Rate-limiting helpers: `adf_gen4_init_num_svc_aes()` and `adf_gen4_get_svc_slice_cnt()`.

## Control Flow
The file is a collection of focused helpers. `adf_gen4_init_device()` masks PM interrupts, sets `DRV_ACTIVE`, and polls for `PM_INIT_STATE`. Ring reset/drain helpers write reset/drain control bits then poll status registers. `adf_gen4_bank_quiesce_coal_timer()` reads interrupt coalescing state from CSR ops, computes a wait bound from hardware cycles and clock frequency, and polls the misc interrupt source register until the timer expires or times out. `adf_gen4_init_thd2arb_map()` validates required callbacks, branches specially for `SVC_DCC`, otherwise derives arbiter masks from object AE/thread masks and ring-pair grouping. `adf_gen4_get_ring_to_svc_map()` derives service-type encoding from firmware object types. The DC builders switch on compression algorithm and fill firmware request config words.

## Dependencies
This file depends on generic driver helpers, PM definitions from `adf_gen4_pm.h`, firmware object metadata callbacks exposed through `adf_hw_device_data`, and compression firmware structures from `icp_qat_fw_comp.h` and `icp_qat_hw_20_comp.h`.

## Integration Points
These helpers are central to gen4 device bring-up and shared-service logic. Other subsystems consume the BAR metadata, heartbeat clock, admin/arbiter offsets, ring reset/drain primitives, service maps, and DC ops. VF migration code in the same subset also calls the bank drain/quiesce helpers directly.

## Risks
This file sits on many critical paths. Service-map derivation depends on multiple function pointers being populated correctly; failures return `-EFAULT` or zero maps. Ring drain and coalescing helpers can time out, which affects suspend/migration scenarios. Compression support is limited to the algorithms explicitly coded. `adf_pfvf_comms_disabled()` returning `0` is also notable: it acts as a benign stub but does not signal an error.

## Test/Build Signals
Most public helpers are exported, indicating heavy reuse. Runtime success signals include powering the device up, programming MSI-X routes, successfully resetting/draining ring pairs, generating consistent service maps, and issuing compression requests that use the built template blocks.
