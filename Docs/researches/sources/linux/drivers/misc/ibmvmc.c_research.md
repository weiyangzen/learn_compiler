# Research: sources/linux/drivers/misc/ibmvmc.c

## Purpose

This file implements the IBM Power Systems Virtual Management Channel misc driver. It exposes `/dev/ibmvmc` to management applications, negotiates a VMC transport with the POWER hypervisor through VIO CRQ queues, manages per-HMC sessions, and moves messages through DMA-backed buffers shared with the hypervisor side.

## Important APIs/Data Structures

- `ibmvmc_fops` exposes `.open`, `.release`, `.read`, `.write`, `.poll`, and `.unlocked_ioctl` for the userspace VMC endpoint.
- `ibmvmc_driver` is the VIO bus driver for compatible `"ibm,vmc"` devices, while `ibmvmc_miscdev` registers the character-device frontend.
- Global `ibmvmc` state and the `hmcs[]` array track driver readiness, negotiated limits, the VIO adapter, HMC sessions, and per-session buffer pools.
- CRQ helpers such as `ibmvmc_send_crq()`, `crq_queue_next_crq()`, `ibmvmc_init_crq_queue()`, and `ibmvmc_reset_crq_queue()` wrap hypervisor queue setup and message transport.
- Session and buffer helpers such as `ibmvmc_get_free_hmc()`, `ibmvmc_return_hmc()`, `ibmvmc_get_free_hmc_buffer()`, and `ibmvmc_free_hmc_buffer()` own allocation state visible to file operations and CRQ handling.
- IOCTLs are implemented by `ibmvmc_ioctl_sethmcid()`, `ibmvmc_ioctl_query()`, and `ibmvmc_ioctl_requestvmc()` using the UAPI constants from `ibmvmc.h`.

## Control Flow

- Module init scrubs tunable parameters, allocates HMC state, registers the misc device, and registers the VIO driver. VIO probe initializes CRQ transport state and reads the DMA window.
- A userspace opener receives an `ibmvmc_file_session`; `VMC_IOCTL_SETHMCID` records the HMC identity, `VMC_IOCTL_REQUESTVMC` asks firmware for a VMC index, and `ibmvmc_setup_hmc()` binds the file to a free HMC session.
- Open setup sends `VMC_MSG_OPEN` to the hypervisor and waits for `ibmvmc_process_open_resp()` to move the HMC into the ready state.
- Reads wait for inbound buffer IDs queued by CRQ message processing, copy payloads from the HMC buffer into userspace, and then return the buffer to the hypervisor with `ibmvmc_send_rem_buffer_resp()` or related responses.
- Writes claim a free DMA buffer, copy user data into it, and send the buffer metadata through `ibmvmc_send_msg()` so the hypervisor can consume the message.
- The interrupt handler schedules tasklet processing. `ibmvmc_crq_process()` drains CRQ entries, dispatches init messages, capability negotiation, open/close responses, add/remove-buffer requests, and signal messages.
- Reset paths use `ibmvmc_reset()`, a reset kthread, CRQ teardown/reinit, session validation, and capability resend to recover from transport errors.

## Dependencies

- POWER VIO and pSeries hypervisor calls: `h_reg_crq`, `h_free_crq`, `h_send_crq`, `h_request_vmc`, DMA window queries, and VIO interrupt plumbing.
- Kernel DMA APIs for coherent CRQ storage and buffer mapping.
- Wait queues, tasklets, spinlocks, mutex-like session ownership through file lifetime, `copy_to_user()`/`copy_from_user()`, and miscdevice registration.
- `ibmvmc.h` provides protocol constants, CRQ layouts, IOCTL numbers, session states, and buffer structures.

## Integration Points

- Userspace integrates through `/dev/ibmvmc` using blocking/nonblocking reads, writes, poll, and the VMC IOCTLs.
- The hypervisor side integrates through CRQ messages and DMA addresses passed in `ibmvmc_crq_msg` fields.
- The VIO device lifecycle controls when the misc frontend can actually communicate; `ibmvmc_ioctl_query()` reports availability and VMC DRC index.
- Module parameters `buf_pool_size`, `max_hmcs`, and `max_mtu` shape negotiated capabilities and buffer memory usage.

## Risks

- Session state is shared between file operations, interrupt/tasklet CRQ processing, and reset handling; missed locking or wakeups can strand userspace or free live buffers.
- DMA ownership flips between the Alpha partition and hypervisor using buffer flags and CRQ responses. Incorrect owner/free/valid transitions risk data corruption or double reuse.
- Reset recovery must coordinate HMC validation, close/open responses, and blocked readers; changing reset order can break recovery after transport events.
- Parameter bounds are security and stability relevant because they affect static allocation sizes and negotiated protocol limits.
- Some read/write flows convert protocol failures into standard errno values, so user-visible behavior depends on careful status mapping.

## Test/Build Signals

- Build coverage requires the pSeries VIO and miscdevice dependencies used by the module.
- Init logs and successful creation of `/dev/ibmvmc` indicate frontend registration; VIO probe logs indicate CRQ setup.
- `VMC_IOCTL_QUERY`, `VMC_IOCTL_SETHMCID`, and `VMC_IOCTL_REQUESTVMC` exercise the main userspace setup path.
- Runtime signals include successful capability negotiation, open responses, message round trips, poll wakeups, and reset recovery without stuck HMC sessions.
