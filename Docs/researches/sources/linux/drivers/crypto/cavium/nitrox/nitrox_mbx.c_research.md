# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_mbx.c

## Purpose
This file implements the PF-to-VF mailbox path used when Nitrox runs in SR-IOV mode. It decodes mailbox interrupts, snapshots VF requests, and sends asynchronous PF responses describing VF mode, queue allocation, device identity, and microcode layout.

## Important APIs/Data Structures
- Mailbox enums: `enum mbx_msg_type` and `enum mbx_msg_opcode` define protocol shape for request, ack, and control operations.
- `struct pf2vf_work`: per-message work item carrying `struct nitrox_vfdev *` and `struct nitrox_device *`.
- Low-level CSR helpers: `pf2vf_read_mbox` and `pf2vf_write_mbox`.
- External APIs: `nitrox_pf2vf_mbox_handler`, `nitrox_mbox_init`, `nitrox_mbox_cleanup`.

## Control Flow
`nitrox_mbox_init` allocates the VF bookkeeping array under `ndev->iov.vfdev`, assigns VF numbers, creates a dedicated workqueue, and enables PF-to-VF mailbox interrupts. `nitrox_mbox_cleanup` disables interrupts, destroys the workqueue, and frees VF state.

When the PF interrupt layer detects mailbox activity, it calls `nitrox_pf2vf_mbox_handler`. That function scans both low and high mailbox interrupt registers, maps a ring number to a VF number with `RING_TO_VFNO`, reads the VF message payload from hardware, allocates a `pf2vf_work`, queues it onto the mailbox workqueue, and clears the interrupt bit in hardware.

The workqueue callback `pf2vf_resp_handler` only actively handles `MBX_MSG_TYPE_REQ`. It forwards those messages to `pf2vf_send_response`, which fills reply data based on the opcode, updates VF state for `VF_UP`/`VF_DOWN`, and writes an ACK back to the VF mailbox.

## Dependencies
- Linux bitmap and workqueue helpers.
- Nitrox CSR access and VF bookkeeping from `nitrox_csr.h`, `nitrox_hal.h`, `nitrox_dev.h`, and protocol definitions reachable through `nitrox_mbx.h`.

## Integration Points
- Called from the PF SR-IOV interrupt path; `nitrox_sriov.c` initializes and destroys this layer.
- Updates `struct nitrox_vfdev` state used by SR-IOV management, including `nr_queues`, `ring`, `state`, and mailbox statistics.
- Uses hardware mailbox interrupt enable/disable helpers from the HAL layer.

## Risks
- `kzalloc(..., GFP_ATOMIC)` failures in interrupt context silently drop mailbox work items, so VFs may observe delayed or missing ACKs under memory pressure.
- The protocol handling is narrow: unknown opcodes are converted to NOP rather than explicit NACKs.
- Queue-to-VF mapping depends on `ndev->iov.max_vf_queues`; incorrect SR-IOV queue sizing would misroute messages.

## Test/Build Signals
- Build signal: small standalone unit compiled only when SR-IOV support pulls in mailbox handling.
- Runtime signals: `atomic64_inc(&vfdev->mbx_resp)` and VF state transitions offer observable mailbox activity.
- Functional validation centers on VF bring-up and teardown, `MSG_OP_VF_MODE`, `MSG_OP_CHIPID_VFID`, and `MSG_OP_MCODE_INFO` requests succeeding after `nitrox_mbox_init`.
