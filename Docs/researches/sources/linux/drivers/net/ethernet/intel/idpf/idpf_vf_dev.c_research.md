# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_vf_dev.c

## Purpose

`idpf_vf_dev.c` installs VF-specific device operations for the IDPF driver. It initializes mailbox control-queue registers, mailbox interrupt registers, data interrupt registers, reset-status registers, VF reset behavior, IDC registration, and static register ranges. This file is the VF-side adapter between generic IDPF code and VF register layout definitions.

## Important APIs and Data Structures

- `idpf_vf_dev_ops_init()` is the exported entry point. It installs VF register operations into `adapter->dev_ops`, assigns the IDC initialization callback, and records static VF mailbox/reset register ranges.
- `idpf_vf_reg_ops_init()` fills `adapter->dev_ops.reg_ops` with VF implementations for control queue register initialization, data interrupt register initialization, mailbox interrupt register initialization, reset register initialization, and reset triggering.
- `idpf_vf_ctlq_reg_init()` fills `struct idpf_ctlq_create_info` register offsets and masks for default mailbox TX and RX queues.
- `idpf_vf_mb_intr_reg_init()` fills `adapter->mb_vector.intr_reg` with mailbox dynamic-control and interrupt-cause-enable register pointers and masks.
- `idpf_vf_intr_reg_init()` fills each data `struct idpf_q_vector` interrupt register block, including dynamic-control register pointers, ITR register pointers, masks, shifts, and a no-IRQ dynamic-control register/value for polling-driven queues.
- `idpf_vf_reset_reg_init()` stores reset status register address and reset-state mask in `adapter->reset_reg`.
- `idpf_vf_trigger_reset()` sends a `VIRTCHNL2_OP_RESET_VF` mailbox message for function reset unless removal is in progress.
- `idpf_idc_vf_register()` registers the adapter as an IDC auxiliary core VF device.

## Control Flow

During VF adapter initialization, generic driver code calls `idpf_vf_dev_ops_init(adapter)`. This delegates to `idpf_vf_reg_ops_init()` to populate callback pointers, sets `adapter->dev_ops.idc_init`, and records static address ranges for the VF mailbox region and reset-status region.

When mailbox control queues are created, generic control-queue code calls `ctlq_reg_init`. For each default mailbox queue, `idpf_vf_ctlq_reg_init()` subtracts the mailbox region start from VF register constants and fills head, tail, length, base-address-high, base-address-low, enable, length, and head masks. TX queues use `VF_ATQ*` registers; RX queues use `VF_ARQ*` registers.

Mailbox interrupt initialization calls `idpf_vf_mb_intr_reg_init()`. It reads the mailbox dynamic-control register offset from negotiated adapter capabilities, converts it to an MMIO pointer, and stores VF mailbox interrupt enable, ITR index, interrupt-cause-enable register, and admin queue cause mask values.

Data interrupt initialization calls `idpf_vf_intr_reg_init(vport, rsrc)`. The function allocates a temporary array sized for reserved vectors, asks generic helper code for available vector register offsets, verifies enough registers exist for requested queue vectors, and then fills every q_vector's interrupt register pointers and masks. It computes RX and TX ITR register addresses from vector ITR base offsets plus spacing, using `IDPF_VF_ITR_IDX_SPACING` as the default. After queue vectors are initialized, it also records a data vector for NOIRQ queues and precomputes the value that enables writeback-on-ITR with interrupt masking.

Reset initialization is simple: `idpf_vf_reset_reg_init()` resolves `VFGEN_RSTAT` and stores `VFGEN_RSTAT_VFR_STATE_M`. Reset triggering is conditional: `idpf_vf_trigger_reset()` sends a reset VF virtchnl message only for `IDPF_HR_FUNC_RESET` and only when the driver is not being removed.

## Dependencies

- Internal headers: `idpf.h`, `idpf_lan_vf_regs.h`, and `idpf_virtchnl.h`.
- VF register constants and masks come from `idpf_lan_vf_regs.h`, including `VF_BASE`, `VF_ATQ*`, `VF_ARQ*`, `VF_INT_DYN_CTL*`, `VF_INT_ITRN_ADDR()`, `VF_INT_ICR0_ENA1`, and `VFGEN_RSTAT`.
- Generic IDPF helpers are required for MMIO address translation, reset register address translation, vector register discovery, reserved vector counts, mailbox messaging, and IDC registration: `idpf_get_reg_addr()`, `idpf_get_rstat_reg_addr()`, `idpf_get_reserved_vecs()`, `idpf_get_reg_intr_vecs()`, `idpf_send_mb_msg()`, and `idpf_idc_init_aux_core_dev()`.
- The interrupt state structures populated here (`struct idpf_intr_reg`, `struct idpf_vec_regs`, `struct idpf_q_vector`, and `struct idpf_q_vec_rsrc`) are defined in the TX/RX header path.
- Virtchnl constants include `VIRTCHNL2_ITR_IDX_0`, `VIRTCHNL2_ITR_IDX_1`, and `VIRTCHNL2_OP_RESET_VF`.

## Integration Points

- Generic queue and interrupt code in `idpf_txrx.c` calls `vport->adapter->dev_ops.reg_ops.intr_reg_init()` during `idpf_vport_intr_init()`. For VF devices, this resolves to `idpf_vf_intr_reg_init()`.
- Generic mailbox/control-queue setup calls the registered `ctlq_reg_init` and `mb_intr_reg_init` callbacks to obtain VF-specific register offsets.
- Generic reset handling uses `reset_reg_init` and `trigger_reset` callbacks installed here.
- IDC setup calls `adapter->dev_ops.idc_init`, which this file maps to VF registration through `IIDC_FUNCTION_TYPE_VF`.
- Static register ranges initialized here are consumed by helpers that translate register offsets into MMIO addresses.

## Risks

- `idpf_vf_intr_reg_init()` indexes `reg_vals` with `rsrc->q_vector_idxs[i] - IDPF_MBX_Q_VEC`; invalid or mailbox-relative vector indexes can underflow or select the wrong register block.
- The NOIRQ dynamic-control register is selected after the loop using the next vector index. This assumes an extra reserved vector exists and that `q_vector_idxs` contains an entry for it.
- Mailbox register offsets are stored relative to `adapter->dev_ops.static_reg_info[0].start`; incorrect static range initialization would produce wrong control-queue register offsets.
- Interrupt mask and shift values are VF-specific. Accidentally sharing PF constants here would make interrupts fail or write the wrong bits.
- `idpf_vf_trigger_reset()` intentionally skips reset messages during removal. Callers must distinguish unload from functional reset correctly or the control plane may see unexpected reset traffic or miss required reset signaling.
- Allocation failure in interrupt register initialization returns `-ENOMEM`; insufficient register discovery returns `-EINVAL`. Callers must unwind NAPI/vector setup correctly.

## Test/Build Signals

- Compile coverage should include VF builds using `idpf_lan_vf_regs.h` so all VF register constants, masks, and helper signatures are checked.
- VF probe should show mailbox queues initialized, mailbox interrupts configured, reset register reads working, and IDC registration using VF function type.
- Vport queue initialization should exercise `idpf_vf_intr_reg_init()` and verify MSI-X vectors, RX/TX ITR register writes, and the NOIRQ dynamic-control path.
- Functional reset testing should confirm `VIRTCHNL2_OP_RESET_VF` is sent for `IDPF_HR_FUNC_RESET` and skipped during remove-in-progress.
- Negative-path testing should cover too few discovered interrupt registers and vector allocation failures to verify the generic interrupt setup unwinds cleanly.
