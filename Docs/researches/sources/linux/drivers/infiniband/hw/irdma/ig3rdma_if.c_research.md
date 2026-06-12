# Research: sources/linux/drivers/infiniband/hw/irdma/ig3rdma_if.c

## Purpose
`ig3rdma_if.c` binds the common IRDMA control plane to IDPF IIDC core auxiliary devices for newer generation RDMA hardware. It configures virtual-channel state, maps PF/VF RDMA MMIO regions, initializes common control hardware, starts/stops vport device control, and handles warning reset events.

## Important APIs/Data Structures
- `ig3rdma_core_auxiliary_drv` is the exported core auxiliary driver for `"idpf.8086.rdma.core"`.
- `ig3rdma_core_probe()` allocates and configures `struct irdma_pci_f`, initializes control hardware, and enables vport device control.
- `ig3rdma_vchnl_send_sync()` wraps `idpf_idc_rdma_vc_send_sync()` and marks the virtual channel down on timeout.
- `ig3rdma_cfg_regions()` maps the primary RDMA region and records additional IIDC memory regions.
- `ig3rdma_cfg_rf()` and `ig3rdma_decfg_rf()` own RF setup/teardown outside the common control init sequence.

## Control Flow
Probe allocates `rf`, initializes virtual channel state through `ig3rdma_vchnl_init()`, maps MMIO regions, fills common RF fields, calls `irdma_ctrl_init_hw()`, stores RF as auxiliary driver data, then enables vport control through IDPF. Failure unwinds control init, region/vchnl setup, and RF allocation.

Remove disables vport control, deinitializes common control hardware, tears down regions and workqueues, and frees RF. The core event handler watches for warning-reset events and marks reset plus `vchnl_up = false`.

## Dependencies
The file includes `main.h`, `<linux/net/intel/iidc_rdma_idpf.h>`, and `ig3rdma_hw.h`. It depends on IDPF IIDC APIs for virtual-channel send, reset, vport control, mapped memory regions, and auxiliary data. It also depends on common virtual-channel initialization through `irdma_sc_vchnl_init()`.

## Integration Points
`main.c` registers this core auxiliary driver and separately handles gen3 vport devices. `ig3rdma_hw.c` consumes the MMIO region setup via `ig3rdma_get_reg_addr()`. `hw.c` uses the configured RF state for CQP, HMC, CCQ, CEQ, PBLE, and AEQ setup.

## Risks
Virtual-channel setup is a prerequisite for control communication; timeout marks the channel down and should prevent later assumptions of liveness. MMIO region mapping mixes an ioremapped primary RDMA region with provider-mapped IO regions, so ownership and teardown must remain balanced. Probe enables vport control only after control init succeeds.

## Test/Build Signals
Build signals include IDPF IIDC API and region structure compatibility. Runtime signals include core auxiliary probe/remove, successful vchnl init, RDMA region mapping, control hardware init, vport control enable/disable, and reset-warning event handling.
