# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_compression.c

## Purpose
This file implements the QAT compression service registration and per-device instance lifecycle. It allocates compression transport rings, exposes instance selection by NUMA node and algorithm capability, and manages the overflow/skid buffer used by data-compression requests.

## Important APIs / Data Structures
- `struct qat_compression_instance` objects are created per configured DC instance and stored on `accel_dev->compression_list`.
- `qat_compression_get_instance_node()` picks a started device and least-used instance, with extra capability filtering for `QAT_ZSTD` and `QAT_LZ4S`.
- `qat_compression_create_instances()` reads `ADF_KERNEL_SEC` config keys and creates `dc_tx` / `dc_rx` rings via `adf_create_ring()`.
- `qat_compression_alloc_dc_data()` allocates `struct adf_dc_data` and DMA-maps the overflow buffer used by compression operations.
- `qat_compression_register()` and `qat_compression_unregister()` bind the service into the ADF service framework.

## Control Flow
On `ADF_EVENT_INIT`, `qat_compression_event_handler()` allocates shared DC data and then creates configured instances. Instance creation parses bank and ring sizing from config, allocates a NUMA-local `qat_compression_instance`, then wires TX and RX rings, with RX using `qat_comp_alg_callback`. Runtime clients call `qat_compression_get_instance_node()` to find a started accelerator and increment both device and instance reference counts. On `ADF_EVENT_SHUTDOWN`, the handler unmaps the overflow buffer, removes rings, drains references by repeated `qat_compression_put_instance()`, and frees each list entry.

## Dependencies
- ADF core device manager, config, and transport APIs such as `adf_devmgr_get_head()`, `adf_cfg_get_param_value()`, `adf_create_ring()`, and `adf_remove_ring()`.
- Firmware sizing constants from `icp_qat_fw.h`.
- Compression algorithm callbacks from the QAT algorithm layer.

## Integration Points
- Consumes per-device configuration keys like `ADF_NUM_DC`, bank numbers, ring sizes, and ring names from the ADF config database.
- Publishes the `"qat_compression"` service through `adf_service_register()`.
- Shares `accel_dev->dc_data` with higher-level compression request code.

## Risks
- The extended capability gate for ZSTD/LZ4S depends on `accel_capabilities_ext_mask`; stale capability data would route requests to unsupported hardware.
- Error unwinding is sensitive because partially created rings and partially referenced instances must be cleaned in order.
- The shutdown path decrements references in a loop based on the current atomic count, so misuse by callers can surface as leaked device references.

## Test / Build Signals
- Built as part of the Intel QAT common driver set rather than as a standalone module.
- Successful init requires valid ADF compression config entries and working ring creation.
- Useful validation signals are service registration success, ring creation success, and clean unload without DMA mapping leaks.
