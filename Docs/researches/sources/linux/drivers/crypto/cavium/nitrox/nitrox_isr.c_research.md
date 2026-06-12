# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_isr.c

## Purpose
- Implements Nitrox interrupt registration and servicing for packet completion, core/error interrupts, and the SR-IOV reduced-vector mode.

## Important APIs/Data Structures
- Fast-path handlers: `nps_pkt_slc_isr()` for packet solicit completions and `nps_core_int_isr()` for global error/mailbox interrupts.
- Error-clear helpers: `clear_nps_core_err_intr()`, `clear_nps_pkt_err_intr()`, `clear_pom_err_intr()`, `clear_pem_err_intr()`, `clear_lbc_err_intr()`, `clear_efl_err_intr()`, and `clear_bmi_err_intr()`.
- Registration APIs: `nitrox_register_interrupts()`, `nitrox_unregister_interrupts()`, `nitrox_sriov_register_interupts()`, and `nitrox_sriov_unregister_interrupts()`.
- Tasklet hook: `nps_core_int_tasklet()` is present as a placeholder for PF/VF recovery work.

## Control Flow
- Packet-ring IRQs read `NPS_PKT_SLC_CNTSX` and schedule the response tasklet when `slc_int` is set.
- Core IRQs read `NPS_CORE_INT_ACTIVE`, clear each asserted error domain, invoke `nitrox_pf2vf_mbox_handler()` on mailbox interrupts, then set the `resend` bit before returning.
- Registration allocates MSI-X vectors, builds `struct nitrox_q_vector` state, requests one IRQ per packet-ring vector plus one non-ring/core vector, and initializes tasklets.
- SR-IOV mode uses only the non-ring vector at entry 192 and a different MSI-X allocation API.

## Dependencies
- Uses PCI/MSI-X, IRQ affinity, tasklets, and Nitrox HAL/common helpers.
- Depends on CSR semantics from `nitrox_csr.h` and queue/device state from `nitrox_dev.h`.

## Integration Points
- Packet completion tasklets call `pkt_slc_resp_tasklet()` declared in `nitrox_common.h`.
- Error recovery re-enables packet rings/ports through `nitrox_hal.c`.
- Mailbox interrupts bridge into PF/VF communication through `nitrox_pf2vf_mbox_handler()`, defined outside this subset.

## Risks
- The ISR layer assumes a fixed vector layout, especially `NON_RING_MSIX_BASE == 192`, which is hardware- and firmware-specific.
- `nps_core_int_tasklet()` is effectively a stub, so complex recovery is not implemented here even though the comments anticipate it.
- SR-IOV registration uses legacy `pci_enable_msix_exact()` / `pci_disable_msix()` rather than the newer vector APIs used in PF mode, increasing maintenance complexity.

## Test/Build Signals
- Build signal: successful linkage requires mailbox, tasklet, and HAL helpers to be present.
- Runtime signal: interrupts should be requested successfully, packet completions should schedule tasklets, and error conditions should be logged and cleared without wedging the device.
