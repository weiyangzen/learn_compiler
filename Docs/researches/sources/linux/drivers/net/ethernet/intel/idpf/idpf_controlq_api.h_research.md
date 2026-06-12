# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_controlq_api.h

## Purpose

This header defines the public software API for IDPF control queues. It provides queue types, create-time register information, message layout, queue state, mailbox opcodes, and function prototypes for queue management and I/O.

## Important APIs/Data Structures

- `enum idpf_ctlq_type` lists mailbox, config, event, and RDMA control queue roles.
- `struct idpf_ctlq_reg` stores register offsets and masks for a queue.
- `struct idpf_ctlq_msg` is the caller-facing message format with source/target identity, opcode, data length, status/func ID, mailbox cookies, and direct/indirect payload context.
- `struct idpf_ctlq_create_info` describes a queue to create, including type, ID, ring length, buffer size, base address output, and register data.
- `struct idpf_ctlq_info` is the queue handle returned to callers.
- `enum idpf_mbx_opc` defines mailbox send-to-control-plane and peer-driver opcodes.
- Public functions include init/add/remove/deinit, send, receive, send-queue clean, and RX buffer posting.

## Control Flow

The header has no runtime flow but defines the lifecycle expected by callers: initialize queues, send/receive messages, clean completed sends, post consumed RX buffers, then remove/deinitialize queues.

## Dependencies

It includes `idpf_mem.h` for DMA memory definitions and forward-declares `struct idpf_hw`. It relies on Linux list/spinlock definitions through includers.

## Integration Points

This API is consumed by the mailbox/virtchnl layer and implemented by `idpf_controlq.c` plus `idpf_controlq_setup.c`. Device-specific register initialization in `idpf_dev.c` fills `struct idpf_ctlq_create_info` before queue creation.

## Risks

Callers must allocate and free indirect payload buffers according to ownership rules: sends keep references until cleaned, receives hand buffers to callers until reposted. Queue type support in the implementation is narrower than the enum; unsupported types return errors. The direct and indirect context sizes are fixed ABI-like limits for descriptor encoding.

## Test/Build Signals

Compile users against the prototypes and exercise mailbox init, control-plane send, receive polling/interrupt paths, TX completion cleanup, and RX buffer recycling. Error tests should cover unsupported queue types, oversized clean/post counts, and no-message receives.
