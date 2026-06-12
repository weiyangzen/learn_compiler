# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_msg.c

## Purpose
This file implements PF-side mailbox receive handling for messages sent by ENETC VFs. It allocates per-VF DMA receive buffers, registers the PSI message MSI-X interrupt, schedules work to process pending VF messages, and returns command status to hardware.

## Important APIs and Data Structures
- `enetc_msg_psi_init()` allocates mailboxes, initializes work, requests the PSI interrupt, configures the interrupt vector, and enables message-received interrupts.
- `enetc_msg_psi_free()` disables interrupts, frees the IRQ, cancels work, and frees mailbox DMA buffers.
- `enetc_msg_task()` processes pending MR bits and calls `enetc_msg_handle_rxmsg()` from `enetc_pf.c`.
- `struct enetc_msg_swbd` entries in `pf->rxmsg[]` carry per-VF DMA mailbox buffers.

## Control Flow
Initialization allocates one coherent buffer per active VF and writes each DMA address into `ENETC_PSIVMSGRCVAR*`. It then requests the shared PSI interrupt vector and enables MR interrupt bits for active VFs.

The ISR disables MR interrupts and schedules work. The worker reads message receive/status registers, iterates over active VFs with pending bits, delegates command parsing/execution to PF code, clears the VF MR bit, writes command status back through `ENETC_PSIMSGRR`, and re-enables interrupts.

Freeing disables interrupts before and after `cancel_work_sync()` to guard against work re-enabling them, then releases buffers.

## Dependencies
- Depends on `struct enetc_pf`, `struct enetc_si`, register macros, and mailbox state from `enetc_pf.h`/`enetc_hw.h`.
- The actual command handler is `enetc_msg_handle_rxmsg()` in `enetc_pf.c`.
- Uses DMA coherent allocation, workqueues, PCI MSI-X vector lookup, and IRQ APIs.

## Integration Points
- Called by `enetc_sriov_configure()` when enabling or disabling VFs.
- Pairs with VF-side send code in `enetc_vf.c`.
- Uses `ENETC_SI_INT_IDX`, shared with the PSI interrupt setup.

## Risks
- Mailbox buffers are sized to `ENETC_DEFAULT_MSG_SIZE`, but current command parsing copies only the supported MAC command size in PF code.
- Interrupt masking/unmasking must remain balanced or VF messages can be lost or interrupt storms can occur.
- Error cleanup in init frees only already allocated mailboxes; IRQ request failures must not leave MR interrupts enabled.
- Work executes outside IRQ context, so PF teardown must synchronize before freeing DMA buffers.

## Test and Build Signals
- Build should include SR-IOV-enabled configurations using the exported PF message init/free functions.
- Runtime tests should enable/disable SR-IOV, send valid and invalid VF MAC-change messages, verify status propagation to the VF, and remove the PF while message work is pending.
