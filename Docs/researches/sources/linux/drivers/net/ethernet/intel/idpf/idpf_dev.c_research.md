# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_dev.c

## Purpose

This file provides PF-specific IDPF device operations. It initializes mailbox, interrupt, reset, PTP, and IDC operation callbacks and sets the static PF register regions used by the driver.

## Important APIs/Data Structures

- Public API: `idpf_dev_ops_init()`.
- Internal register setup: `idpf_ctlq_reg_init()`, `idpf_mb_intr_reg_init()`, `idpf_intr_reg_init()`, `idpf_reset_reg_init()`, and `idpf_ptp_reg_init()`.
- Reset and IDC callbacks: `idpf_trigger_reset()` and `idpf_idc_register()`.
- `struct idpf_dev_ops` and `struct idpf_reg_ops` receive callback pointers.
- PF register macros from `idpf_lan_pf_regs.h` define mailbox, interrupt, reset, and PTP register offsets/masks.

## Control Flow

`idpf_dev_ops_init()` calls `idpf_reg_ops_init()`, assigns the IDC init callback, and records static mailbox and reset-status register ranges. Later driver code calls these function pointers to populate control queue create-info registers, mailbox interrupt registers, traffic interrupt registers, reset registers, and PTP command masks.

`idpf_intr_reg_init()` allocates a temporary vector-register table, asks the control plane/register helper for available vector registers, validates there are enough for the requested vectors, fills per-vector dynamic-control and ITR pointers, and records a NOIRQ dynamic-control register/value.

## Dependencies

The file includes `idpf.h`, PF LAN register definitions, virtchnl declarations, and PTP declarations. It depends on helpers such as `idpf_get_reg_addr()`, `idpf_get_rstat_reg_addr()`, `idpf_get_reg_intr_vecs()`, `idpf_get_reserved_vecs()`, and IDC registration functions.

## Integration Points

This file connects generic IDPF code to PF hardware register layout. Control queue initialization uses `ctlq_reg_init`; interrupt allocation uses `intr_reg_init` and `mb_intr_reg_init`; reset handling uses `reset_reg_init` and `trigger_reset`; PTP setup uses `ptp_reg_init`; RDMA/IDC setup uses `idc_init`.

## Risks

Register offsets are adjusted relative to static MMIO region starts, so incorrect region setup can point queue registers at the wrong BAR address. `idpf_intr_reg_init()` indexes vector arrays based on reserved vector IDs and assumes a valid mailbox vector offset; bad control-plane data can yield `-EINVAL`. `idpf_ptp_reg_init()` assumes `adapter->ptp` is allocated before the callback is used.

## Test/Build Signals

Build with IDPF PF support. Runtime signals include successful control queue register programming, mailbox interrupt enablement, traffic interrupt setup for all requested vectors, software reset triggering through PFGEN control, IDC core device registration, and PTP operation when PTP support is enabled.
