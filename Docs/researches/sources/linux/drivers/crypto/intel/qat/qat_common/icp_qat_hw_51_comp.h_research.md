# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp.h

## Purpose
Provides generation-5.1 typed builders for compression and decompression CSR words, covering newer knobs such as DMM algorithm selection and updated block-memory sizing fields.

## Important APIs/data structures
Defines `struct icp_qat_hw_comp_51_config_csr_lower`, `struct icp_qat_hw_comp_51_config_csr_upper`, `struct icp_qat_hw_decomp_51_config_csr_lower`, and `struct icp_qat_hw_decomp_51_config_csr_upper`. Inline builders are `ICP_QAT_FW_COMP_51_BUILD_CONFIG_LOWER()`, `...UPPER()`, `ICP_QAT_FW_DECOMP_51_BUILD_CONFIG_LOWER()`, and `...UPPER()`.

## Control flow
Like the 2.0 variant, callers choose typed enum values and the inline helpers pack them into 32-bit register words. The 5.1 path omits the explicit byte swap present in the 2.0 builder.

## Dependencies
Depends on `icp_qat_fw.h` and `icp_qat_hw_51_comp_defs.h`.

## Integration points
Used by compression configuration code for newer QAT hardware generations that support the 5.1 register model and Zstd-specific tuning.

## Risks
This header intentionally exposes only a subset of the many 5.1 definition fields; callers needing omitted knobs must combine it with the defs header carefully. Reusing 2.0 assumptions here would misprogram buffer sizing and feature bits.

## Test/build signals
Build success depends on enum compatibility with the defs header. Runtime signals are correct hardware behavior on newer compression engines, especially for Zstd or LZ4 checksum-related settings.
