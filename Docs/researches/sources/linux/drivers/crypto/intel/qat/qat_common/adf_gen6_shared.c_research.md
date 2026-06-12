# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_shared.c

## Purpose
Provides a thin GEN6 compatibility shim that reuses existing GEN4 configuration, CSR, PF/VF, and VF migration helpers for GEN6 devices.

## Important APIs/Data Structures
Exports `adf_gen6_init_pf_pfvf_ops`, `adf_gen6_init_hw_csr_ops`, `adf_gen6_comp_dev_config`, `adf_gen6_no_dev_config`, and `adf_gen6_init_vf_mig_ops`.

## Control Flow
Each function immediately forwards to a GEN4 helper or common config routine and exports the symbol for device-specific probe code. There is no local state or branching beyond the direct delegation.

## Dependencies
Depends on GEN4 headers `adf_gen4_config.h`, `adf_gen4_hw_csr_data.h`, `adf_gen4_pfvf.h`, and `adf_gen4_vf_mig.h`, plus Linux symbol export support.

## Integration Points
Called from GEN6 hardware-data setup code to populate ops tables and configuration callbacks without duplicating GEN4 logic.

## Risks
This file assumes GEN4 behavior remains semantically valid for GEN6. Any GEN6-only divergence in CSR layout, PF/VF semantics, or migration state would have to be handled elsewhere or these wrappers would become misleading.

## Test/Build Signals
Good build signal is successful symbol export and link resolution against GEN4 helpers. No runtime self-checks exist in the wrapper itself.
