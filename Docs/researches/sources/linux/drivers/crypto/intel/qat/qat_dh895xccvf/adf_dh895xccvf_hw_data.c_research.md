# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xccvf/adf_dh895xccvf_hw_data.c

## Purpose
This file defines the minimal hardware description for the DH895xCC SR-IOV virtual function. It supplies fixed masks and counts, VF-specific interrupt/admin behavior, and generic Gen2 configuration hooks needed by the QAT core.

## Important APIs / Data Structures
- `adf_init_hw_data_dh895xcciov()` fills the VF `adf_hw_device_data`.
- Accessors such as `get_accel_mask()`, `get_ae_mask()`, `get_num_accels()`, `get_num_aes()`, and BAR helpers return fixed VF values.
- `adf_vf_int_noop()` and `adf_vf_void_noop()` stand in for PF-only functionality the VF cannot perform directly.
- `adf_clean_hw_data_dh895xcciov()` decrements class instance tracking.

## Control Flow
The VF PCI probe allocates `adf_hw_device_data` and calls `adf_init_hw_data_dh895xcciov()`. That initializer fills limits, queue geometry, PF/VF messaging hooks, interrupt allocators, and generic Gen2 config callbacks. Cleanup decrements the device-class instance count and refreshes class indexing.

## Dependencies
- Generic Gen2 config and CSR support.
- VF PF/VF messaging helpers such as `adf_vf2pf_notify_init()` and `adf_vf2pf_notify_shutdown()`.
- VF ISR allocation helpers.

## Integration Points
- Hardware-description provider for the DH895xCC VF PCI driver.
- Connects the VF to the PF/VF messaging path instead of PF-local admin or interrupt programming.

## Risks
- The VF uses many no-op hooks; callers must respect that certain PF behaviors are intentionally unavailable.
- Fixed single-accelerator/single-engine assumptions are fundamental to VF operation and would break if reused for other devices.

## Test / Build Signals
- Runtime signals include successful VF probe, PF/VF init notification, and correct one-bank ring geometry.
- Class index updates are a useful multi-VF sanity signal.
