# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_config.c

## Purpose
This file synthesizes the kernel-facing configuration for a generation-2 QAT device. It populates config sections and per-instance ring settings for crypto and compression services based on hardware capability and CPU/bank counts.

## Important APIs/Data Structures
- `adf_gen2_crypto_dev_config()`: emits `ADF_CY*` keys for asymmetric/symmetric ring banks, sizes, TX/RX indices, affinity, and coalescing timers.
- `adf_gen2_comp_dev_config()`: emits `ADF_DC*` keys for compression ring assignment and counts.
- `adf_gen2_dev_config()`: top-level orchestrator that creates sections, runs the service-specific builders, saves heartbeat config, and marks the device configured.
- Key external APIs: `adf_cfg_section_add()`, `adf_cfg_add_key_value_param()`, `adf_hw_dev_has_crypto()`, `adf_hw_dev_has_compression()`, and `adf_heartbeat_save_cfg_param()`.

## Control Flow
`adf_gen2_dev_config()` adds `ADF_KERNEL_SEC`, `Accelerator0`, and `ADF_GENERAL_SEC` in sequence. It then calls the crypto and compression builders. Each builder computes an instance count from `num_online_cpus()` and `GET_MAX_BANKS(accel_dev)`, loops over instances, and emits a fixed set of key/value pairs. On any failure the function logs and aborts immediately; on success it records the default heartbeat timer and sets `ADF_STATUS_CONFIGURED`.

## Dependencies
The file depends on the generic config layer (`adf_cfg.h`, `adf_cfg_strings.h`), device capability helpers from `adf_common_drv.h`, and service-facing headers `qat_crypto.h`, `qat_compression.h`, and `adf_transport_access_macros.h`. It also depends on heartbeat support.

## Integration Points
The generated keys are consumed by later instance/ring setup code in the broader QAT stack. The config emitted here directly reflects service availability, bank layout, and ring numbering conventions that other transport and service code must match.

## Risks
Ring sizes and TX/RX indices are hard-coded, so any hardware/firmware expectation change must be updated here. Partial config writes are possible before an error path returns, which means callers must tolerate a failed configuration attempt after some state was already inserted into the config database. Instance count policy is tied to online CPUs and may not reflect desired NUMA or performance tuning.

## Test/Build Signals
The file exports `adf_gen2_dev_config()` with `EXPORT_SYMBOL_GPL`, showing it is a reusable common helper. Build-time integration is through kernel config infrastructure and heartbeat support; run-time validation is mostly through whether configuration insertion succeeds and whether downstream ring creation matches the emitted keys.
