# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_adminq.c

## Purpose
This file implements low-level Admin Send Queue and Admin Receive Queue management for the iavf VF driver. It allocates DMA/virtual queue storage, configures VF AdminQ registers, sends commands, waits for completions, cleans descriptors, receives events, and shuts queues down.

## Important APIs/Data Structures
- Public functions include `iavf_init_adminq`, `iavf_shutdown_adminq`, `iavf_asq_send_command`, `iavf_asq_done`, `iavf_clean_arq_element`, and `iavf_fill_default_direct_cmd_desc`.
- Internal helpers allocate/free ASQ and ARQ rings and buffers, configure ASQ/ARQ registers, initialize/shutdown each queue, and clean ASQ completions.
- `struct iavf_adminq_ring` stores descriptor DMA memory, command/buffer metadata, count, buffer size, and ring indices.
- `struct iavf_asq_cmd_details` controls callback, cookie, flag overrides, async/postpone behavior, and optional writeback descriptor.
- `struct iavf_arq_event_info` returns receive descriptor metadata and message buffer contents to callers.
- Hardware registers include VF ATQ/ARQ head, tail, length, base-address, and critical/error bits.

## Control Flow
- Initialization validates queue depths and buffer sizes, sets ASQ timeout, initializes ASQ, then ARQ. Each queue allocates descriptor rings, buffer-info arrays, per-entry DMA buffers, writes base/length registers, and verifies base programming.
- Shutdown optionally sends `iavf_aq_queue_shutdown` if ASQ is alive, then shuts down ASQ and ARQ under their mutexes, clears hardware registers, marks queues uninitialized, and frees buffers/rings.
- Sending a command locks ASQ, validates initialization and hardware head, copies command details, applies flag overrides, validates indirect buffer size and async/postpone semantics, cleans completed descriptors, copies descriptor and optional indirect buffer into the ring, advances `next_to_use`, rings the tail unless postponed, optionally polls for completion, copies writeback data, maps AQ retval to status, records last AQ status, and returns.
- ARQ cleaning locks ARQ, compares hardware head with `next_to_clean`, copies descriptor/message data to caller, restores descriptor buffer address/length for reuse, advances tail and local indices, reports pending events, and unlocks.

## Dependencies
- Includes iavf status, hardware type/register, AdminQ, and prototype headers.
- Uses iavf DMA/virtual memory allocation helpers, register accessors, endian helpers, mutexes, delay loops, debug logging, and common AQ command helpers.

## Integration Points
- The VF driver uses ASQ to send direct and indirect AdminQ commands, including virtchnl messages to the PF.
- ARQ event cleaning feeds higher-level adminq task logic that processes PF messages and asynchronous events.
- `iavf_common.c` builds RSS and PF-message commands on top of `iavf_asq_send_command`.

## Risks
- Queue initialization and unwind paths must free exactly the buffers already allocated; leaks or double frees affect probe/reset reliability.
- Ring index wraparound and descriptor reuse must stay synchronized with hardware head/tail registers.
- Synchronous command waiting uses polling and timeouts; incorrect timeout handling can report false failures or hang admin operations.
- Indirect command buffer sizes are bounded by configured ASQ buffer size; callers must pass correct sizes for firmware ABI structs.
- Mutex coverage is essential because AdminQ operations can be triggered from workers and reset paths.

## Test/Build Signals
- Build coverage requires AdminQ register and memory helper definitions to match this implementation.
- Runtime signals include successful AdminQ initialization during probe/reset, PF virtchnl message exchange, clean shutdown on remove, timeout/error diagnostics, and ARQ event processing without queue-full/no-work anomalies.
