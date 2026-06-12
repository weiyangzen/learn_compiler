# Research: sources/linux/drivers/crypto/cavium/cpt/cptvf_mbox.c

## Purpose
- Implements the VF side of the CPT mailbox protocol, including synchronous request/ack waits used during VF bring-up and teardown.

## Important APIs/Data Structures
- `cptvf_send_msg_to_pf()` writes mailbox registers visible to the PF.
- `cptvf_handle_mbox_intr()` decodes PF replies and updates `pf_acked`, `pf_nacked`, `vfid`, and `vftype`.
- `cptvf_send_msg_to_pf_timeout()` is the synchronous wait loop used by all public mailbox operations.
- Public helpers are `cptvf_check_pf_ready()`, `cptvf_send_vq_size_msg()`, `cptvf_send_vf_to_grp_msg()`, `cptvf_send_vf_priority_msg()`, `cptvf_send_vf_up()`, and `cptvf_send_vf_down()`.

## Control Flow
- Each public helper prepares a `struct cpt_mbox`, sends it through `cptvf_send_msg_to_pf_timeout()`, and returns `-EBUSY` or `-EINVAL` on timeout/NACK.
- The timeout helper clears ACK/NACK flags, sends the message, then polls in 10 ms sleeps for up to 2 seconds.
- Incoming mailbox interrupts are handled asynchronously by `cptvf_handle_mbox_intr()`, which flips the ACK/NACK booleans observed by the waiter.

## Dependencies
- Uses `struct cpt_vf` from `cptvf.h` and shared mailbox/register definitions from `cpt_common.h`.
- Relies on the MISC IRQ path in `cptvf_main.c` to invoke `cptvf_handle_mbox_intr()`.

## Integration Points
- This file is on the critical path for VF probe and remove in `cptvf_main.c`.
- It must remain protocol-compatible with the PF-side implementation in `cptpf_mbox.c`.

## Risks
- The synchronous polling design depends on interrupts being delivered while sleeping; if mailbox interrupts are masked or lost, bring-up stalls until timeout.
- ACK/NACK state is stored in plain booleans without locking, relying on simple interrupt/process context ordering.

## Test/Build Signals
- Build signal: all public mailbox helpers are consumed by `cptvf_main.c`.
- Runtime signal: READY, QLEN, QBIND, PRIORITY, UP, and DOWN exchanges must complete for VF lifecycle operations to succeed.
