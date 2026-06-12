# Research: sources/linux/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.h

## Purpose

This header defines constants, protocol helpers, adapter structures, state flags, and hypervisor-call wrappers for the IBM virtual SCSI target driver. It is the shared private contract between `ibmvscsi_tgt.c` and `libsrp.c`.

## Important APIs and Data Structures

- Protocol constants describe queue sizing, supported SRP buffer formats, SCSI LUN addressing, return codes, timer periods, and maximum RDMA transfer sizes.
- `struct dma_window` and `struct target_dds` capture local/remote DMA window identity, unit address, and partition identity.
- `struct client_info` records negotiated client SRP version, partition name/number, MAD version, and OS type.
- `struct timer_cb` tracks the response queue service timer and how long the client has failed to service its queue.
- `struct cmd_queue` describes the registered CRQ command queue: base address, DMA token, mask, current index, and size.
- `struct iu_rsp` stores response CRQ metadata: format, solicited/unsolicited notification bits, IU length, and tag.
- `struct ibmvscsis_cmd` embeds target-core command state and stores the associated SRP IU entry, response metadata, worker, adapter pointer, abort relationship, sense buffer, timestamp, flags, and command type.
- `struct ibmvscsis_tport` and `struct ibmvscsis_nexus` are target-core fabric objects for port, TPG, and session state.
- `struct scsi_info` is the adapter state object containing queues, state flags, DMA buffers, credits, locks, CRQ state, timer, client info, workqueue, VIO device, SRP target, TPG, tasklet, and work item.
- Macros such as `TARGET_STOP()`, `PREP_FOR_SUSPEND_FLAGS`, `vio_iu()`, `READ_CMD()`, and `WRITE_CMD()` centralize common state and IU access tests.

## Control Flow

The header encodes the target driver's control-flow vocabulary. State fields in `struct scsi_info` move from no queue or wait-enabled states through connection, SRP processing, idle wait, error disconnect, and unconfiguration. Flag fields capture concurrent conditions such as processing a MAD, closed CRQ, client failure, response queue down, scheduled disconnect, suspend-preparation events, and removal waiting. The C file uses these fields to decide whether the interrupt path can process CRQs, whether disconnect work must be scheduled, and whether command resources can be returned immediately.

## Dependencies

This header includes Linux interrupt definitions and local `libsrp.h`. It relies on target-core types such as `struct se_cmd`, `struct se_session`, `struct se_wwn`, and `struct se_portal_group` through included helper headers in the C file and through `libsrp.h`'s SRP definitions. It depends on Power hypervisor constants and functions used by the wrapper macros.

## Integration Points

- The hypervisor wrapper macros are the file's low-level integration with Power firmware for CRQ registration/free/send, VIO control, and cross-partition RDMA copies.
- The `struct scsi_info` fields integrate VIO device state, target-core session/TPG state, SRP buffer pools, and internal queues.
- `SUPPORTED_FORMATS` communicates descriptor support during SRP login and capability handling.
- State and flag macros are shared by interrupt, workqueue, timer, removal, and target-core callback paths.

## Risks

- `struct scsi_info` mixes fields accessed from interrupt/tasklet, workqueue, timer, and target-core contexts. Correct locking around `intr_lock` is required.
- State and flag constants are bitmasks in integer fields, but some state values are treated as mutually exclusive states while others are OR-able masks; confusing the two can break `TARGET_STOP()` or disconnect decisions.
- Hypervisor wrapper macros hide argument shape and return semantics. Callers must still handle `H_BUSY`, `H_CLOSED`, `H_PERMISSION`, and parameter errors explicitly.
- Queue sizing constants must stay compatible with CRQ page allocation and power-of-two masking.

## Test and Build Signals

- Successful compilation of both `ibmvscsi_tgt.c` and `libsrp.c` validates the structure and macro contract.
- Runtime signals include correct transition through wait-enabled, connection, and SRP-processing states, plus clean return to idle/unconfigured states on logout or remove.
- Stress should include simultaneous command completions, MAD handling, task management, disconnect scheduling, and response queue timeout handling because these paths all mutate the state/flag fields defined here.
