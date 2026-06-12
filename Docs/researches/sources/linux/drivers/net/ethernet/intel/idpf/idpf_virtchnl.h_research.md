# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_virtchnl.h

## Purpose
`idpf_virtchnl.h` declares the IDPF Virtchnl2 control-plane interface used across the driver. It defines transaction state, transaction parameters, queue-set abstractions, and the public functions that send mailbox operations for vports, queues, vectors, filters, RSS, stats, loopback, SR-IOV, RDMA IDC, and mailbox/core lifecycle.

## Important APIs/data structures
- `enum idpf_vc_xn_state` models transaction lifecycle: idle, waiting, completed success, completed failure, shutdown, and async.
- `struct idpf_vc_xn` stores the completion, spinlock-protected state, reply buffer, reply size, async callback, opcode, ring index, and salt used by mailbox cookies.
- `struct idpf_vc_xn_params` is the caller-facing transaction descriptor for `idpf_vc_xn_exec()`.
- `async_vc_cb` defines async response callbacks with adapter, transaction, and control-queue message context.
- `struct idpf_queue_ptr` and `struct idpf_queue_set` provide a typed collection of RX, TX, buffer, and completion queues for batched Virtchnl2 operations.
- The header exposes lifecycle APIs such as `idpf_init_dflt_mbx()`, `idpf_vc_core_init()`, `idpf_vc_xn_shutdown()`, and many `idpf_send_*_msg()` helpers.

## Control flow
Most users construct a typed Virtchnl2 payload and call a send helper declared here. For generic operations, callers fill `struct idpf_vc_xn_params` and call `idpf_vc_xn_exec()`, which sends through the mailbox and optionally waits for a reply. Queue batch users allocate an `idpf_queue_set`, fill each `qs[]` entry with a queue type and pointer, then call enable, disable, or config helpers. Mailbox users call `idpf_send_mb_msg()` and service replies through `idpf_recv_mb_msg()`.

## Dependencies
The header includes `virtchnl2.h` for opcodes and wire structures. It forward-declares IDPF driver structures to avoid pulling in all driver internals, but its prototypes depend on adapter, vport, queue, vector, RSS, stats, and IDC/RDMA types defined elsewhere in the IDPF driver and kernel networking headers.

## Integration points
This header is the bridge between feature-specific modules and the central virtchnl implementation. PTP, XDP/vport queue setup, ethtool RSS/filter code, statistics paths, SR-IOV configuration, netdev setup/teardown, and RDMA IDC all use declarations from this file. `idpf_vport_deinit_queue_reg_chunks()` also provides an inline cleanup hook for persistent vport queue-register chunk storage.

## Risks
The async callback contract is easy to misuse: the header explicitly warns that async receive buffers cannot live on the stack. The transaction cookie fields are only eight bits each, so correctness depends on salt validation and bounded ring indexes. `idpf_queue_set` is a flexible-array structure; callers must allocate the right count and fill only valid queue pointers for each declared queue type.

## Test/build signals
Compile signals include successful inclusion from both control-plane and feature-specific files without circular dependencies, correct prototype matching with `idpf_virtchnl.c`, and successful builds with PTP/RDMA/XDP-related consumers. Runtime signals come from successful synchronous transaction replies, safe async MAC/PTP responses, and correct queue-set based config/enable/disable paths.
