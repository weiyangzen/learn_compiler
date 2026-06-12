# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_arc_aux_regs.h

## Purpose
This header maps the `DCORE0_EDMA0_QM_ARC_AUX` register bank, the ARC auxiliary control surface attached to the EDMA0 queue manager. It exposes ARC run/halt/reset control, address-window bases for SRAM/PCIe/HBM/CFG spaces, DCCM settings, region configuration, ordering control, and assorted debug/status registers.

## Important APIs/data structures
- ARC lifecycle control: `RUN_HALT_REQ`, `RUN_HALT_ACK`, `RST_VEC_ADDR`, `DBG_MODE`, `ARC_RST`, `ARC_RST_REQ`, `WAKE_UP_EVENT`.
- Topology identity: `CLUSTER_NUM`, `ARC_NUM`.
- Memory window and system-address bases: `DCCM_SYS_ADDR_BASE`, `SRAM_*`, `PCIE_*`, `CFG_*`, `HBM*_*`.
- CTI and debug integration: `CTI_AP_STS`, `CTI_CFG_MUX_SEL`.
- Region programming: `ARC_REGION_CFG_0..15`.
- DCCM termination/security: `DCCM_TRMINATE_AWADDR_ERR`, `DCCM_TRMINATE_ARADDR_ERR`, `CFG_DCCM_TERMINATE_*`, `CFG_DCCM_SECURE_REGION`.
- Ordering and access-engine controls: `ARC_AXI_ORDERING_*`, `ARC_ACC_ENGS_BUSER`, `MME_ARC_UPPER_DCCM_EN`.
- Address span: `0x41C8100` through `0x41C8920`, 284 registers.

## Control flow
This bank is likely used during bring-up and debug:
1. Set reset vector and memory window bases.
2. Release/reset/halt the ARC microcontroller as needed.
3. Configure secure/termination behavior and region windows.
4. Observe ACK/status/debug registers during ARC firmware execution.

## Dependencies
- Pure register offsets; field meanings for many control words are external to this subset.
- Integrated with the EDMA0 queue manager and any ARC firmware/control-plane code.
- Related address programming in `dcore0_edma0_qm_regs.h`.

## Integration points
- Queue-manager ARC firmware boot and reset flows.
- Board bring-up for memory aperture mapping.
- Low-level debug of ARC stalls, misrouting, or DCCM access violations.

## Risks
- Incorrect base-address programming can make ARC firmware fetch or data accesses fail silently.
- Security and termination registers imply fault-injection or isolation behavior that should not be toggled casually.
- The bank is large and heterogeneous; it benefits from a dedicated abstraction rather than direct scattered register writes.

## Test/build signals
- Build signal: compile-time only.
- Runtime signal: ARC halt/ack transitions, successful firmware boot, and correct region/window visibility.
- Debug signal: DCCM termination and ordering registers are especially important when ARC accesses deadlock or fault.
