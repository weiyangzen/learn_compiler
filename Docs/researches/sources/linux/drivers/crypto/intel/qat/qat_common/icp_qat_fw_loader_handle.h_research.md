# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_fw_loader_handle.h

## Purpose
Defines the host-side handle structures used by QAT firmware loading and authentication code to track accelerator-engine state, chip-specific loader capabilities, mapped CSR windows, and firmware object handles.

## Important APIs/data structures
Important structures are `struct icp_qat_fw_loader_ae_data`, `struct icp_qat_fw_loader_hal_handle`, `struct icp_qat_fw_loader_chip_info`, `struct icp_qat_fw_loader_handle`, and `struct icp_firml_dram_desc`. These hold AE state masks, ustore accounting, chip feature flags like `fw_auth`, `css_3k`, `dual_sign`, FCU CSR offsets, PCI device accessors, and mapped MMIO bases for SRAM and capability CSRs.

## Control flow
This file is data-only. It supports a firmware-loading control flow in which higher code first discovers chip traits, then fills a loader handle with MMIO mappings and object handles, and finally uses the nested AE arrays and CSR offsets to authenticate, load, and start firmware.

## Dependencies
Depends on `icp_qat_uclo.h` for firmware object metadata and on kernel PCI/MMIO types through transitively included headers.

## Integration points
Referenced by HAL and loader code that needs a single aggregate object spanning chip description, firmware parser state, and mapped device resources. `icp_qat_hal.h` uses this handle in register accessor macros.

## Risks
This header centralizes many low-level ownership relationships without explicit lifetime rules, so stale mappings or partially initialized handles would be dangerous. Chip feature booleans directly affect firmware-auth behavior and image format handling, making wrong initialization high impact.

## Test/build signals
Build success requires consistent structure visibility between loader and HAL code. Runtime signals include successful firmware authentication/load operations and sensible AE accounting fields during bring-up.
