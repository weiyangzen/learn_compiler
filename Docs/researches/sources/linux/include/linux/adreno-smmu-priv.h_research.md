# Research: sources/linux/include/linux/adreno-smmu-priv.h

## Purpose
This header defines the private coordination interface between the Adreno GPU driver and the Adreno-specific ARM SMMU integration.

## Important APIs/Data Structures
`struct adreno_smmu_fault_info` carries fault address, TTBR0, context ID, FSR, FSYNR values, and CBFRSYNRA. `struct adreno_smmu_priv` stores a cookie and callbacks for TTBR1 retrieval, TTBR0 configuration, fault info, stall control, translation resume, and optional PRR bit/address programming.

## Control Flow
When the GPU driver attaches its domain, the SMMU side populates callbacks and a cookie. During context switches or faults, the GPU driver calls back to configure TTBR0, query fault state, control stall-on-fault, and resume translation.

## Dependencies
It depends on `io_pgtable_cfg`, physical addresses, and bool/integer types.

## Integration Points
The interface connects `drm/msm` GPU code with Adreno SMMU code without exposing the full SMMU internals.

## Risks
Callbacks must be valid for the lifetime of the attached domain. Fault-stall handling requires the GPU driver to resume translation correctly, or the GPU/SMMU can remain wedged.

## Test/Build Signals
Build signals come from Adreno GPU and SMMU drivers. Runtime signals include successful GPU context switching, informative fault logs, and recovery from stalled faults.
