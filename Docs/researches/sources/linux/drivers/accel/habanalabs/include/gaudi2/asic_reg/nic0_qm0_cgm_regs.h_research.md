# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_cgm_regs.h

## Purpose
This header defines the compact clock-gating manager register window for the `NIC0_QM0` queue manager. It exposes just enough MMIO addresses to configure clock gating behavior and inspect its status.

## Important APIs/Data Structures
The exported interface is three address macros: `mmNIC0_QM0_CGM_CFG`, `mmNIC0_QM0_CGM_STS`, and `mmNIC0_QM0_CGM_CFG1`. The file therefore models a minimal control/status block rather than a rich data structure.

## Control Flow
The implied programming sequence is straightforward: write `CFG` or `CFG1` to select clock-gating behavior, then read `STS` to confirm the queue manager reached the expected state. There is no in-header logic; all control flow lives in driver code that consumes these offsets.

## Dependencies
The header is auto-generated and depends on the shared naming convention used across Gaudi2 `asic_reg` headers. It is typically paired with the much larger `nic0_qm0_regs.h` block and may be included through `gaudi2_regs.h`.

## Integration Points
Power-management or bring-up code for the NIC queue manager integrates here when it needs to idle or wake the `NIC0_QM0` block without touching the rest of the queue manager register space. It complements global QMAN configuration rather than replacing it.

## Risks
The main risk is writing CGM policy at the wrong time: gating clocks while the queue manager is active could hide functional bugs or create hard-to-diagnose stalls. Another risk is limited observability; with only one status register, consumers must infer broader state from a small surface.

## Test/Build Signals
Build validation is limited to successful inclusion and macro resolution. Runtime validation would come from reads of `mmNIC0_QM0_CGM_STS` during power-management sequences and from confirming the queue manager still operates after CGM transitions.
