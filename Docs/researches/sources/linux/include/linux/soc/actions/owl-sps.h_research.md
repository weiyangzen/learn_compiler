# Research: sources/linux/include/linux/soc/actions/owl-sps.h

## Purpose
Exposes the Actions Semi Owl SPS helper used to set or clear SoC power-gating state through SPS control and acknowledgement bits.

## Important APIs/Data Structures
The single API is `owl_sps_set_pg(void __iomem *base, u32 pwr_mask, u32 ack_mask, bool enable)`. The power mask selects control bits, the acknowledgement mask selects status bits, and `enable` selects the requested gate state.

## Control Flow
Callers pass an MMIO base and mask pair to the implementation, which updates SPS power-gate control and waits for acknowledgement. The header only declares the contract.

## Dependencies
Requires MMIO pointer annotations, fixed-width integers, and boolean support from normal kernel includes. The mask values are tied to Owl SPS register layout.

## Integration Points
Owl power-domain, reset, or clock code can use the helper while sequencing device power transitions.

## Risks
Wrong masks can gate the wrong block or wait forever on an unrelated acknowledgement bit. Callers must quiesce dependent devices before disabling power.

## Test/Build Signals
Build signals are Actions SoC power-management users compiling. Runtime signals include power transitions completing without timeout and devices probing, suspending, and resuming after domain changes.
