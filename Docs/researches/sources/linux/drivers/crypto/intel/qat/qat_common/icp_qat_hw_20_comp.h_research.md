# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp.h

## Purpose
Builds generation-2.0 compression and decompression CSR configuration words from typed software enums, hiding the bit packing and byte swapping required by that hardware format.

## Important APIs/data structures
Defines typed config containers `struct icp_qat_hw_comp_20_config_csr_lower`, `struct icp_qat_hw_comp_20_config_csr_upper`, `struct icp_qat_hw_decomp_20_config_csr_lower`, and `struct icp_qat_hw_decomp_20_config_csr_upper`. Exposes inline builders `ICP_QAT_FW_COMP_20_BUILD_CONFIG_LOWER()`, `...UPPER()`, `ICP_QAT_FW_DECOMP_20_BUILD_CONFIG_LOWER()`, and `...UPPER()`.

## Control flow
Callers fill the small enum-based config structs, pass them into the inline builders, and receive swabbed 32-bit CSR words suitable for firmware or hardware programming. No runtime branching exists beyond the explicit field packing done by the helpers.

## Dependencies
Depends on `linux/swab.h`, `icp_qat_hw_20_comp_defs.h`, and generic bitfield helpers from `icp_qat_fw.h`.

## Integration points
Used by compression context-building code outside this file set when targeting QAT 2.0-style compression hardware.

## Risks
The byte swap is part of the contract, so callers cannot treat these values as host-endian register images. Mixing 2.0 builders with 5.1 defs or vice versa would yield valid-looking but incorrect CSR values.

## Test/build signals
Build success depends on enum and macro consistency with the defs header. Runtime signals are correct compression/decompression mode selection and absence of hardware misconfiguration symptoms on 2.0 devices.
