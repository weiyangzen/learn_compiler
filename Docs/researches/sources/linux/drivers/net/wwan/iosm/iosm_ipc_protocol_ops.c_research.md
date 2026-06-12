# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_protocol_ops.c

## Purpose
Implements the Intel IOSM shared-memory IPC protocol operations used to exchange control messages and transfer descriptors between the application processor and modem/control processor. The file prepares AP-to-CP messages, advances the shared message ring, processes modem completions, manages UL/DL descriptor rings, and cleans up per-pipe DMA/SKB resources.

## Important APIs/Data Structures
Exports `ipc_protocol_msg_prep`, `ipc_protocol_msg_hp_update`, `ipc_protocol_msg_process`, `ipc_protocol_ul_td_send`, `ipc_protocol_ul_td_process`, `ipc_protocol_dl_td_prepare`, `ipc_protocol_dl_td_process`, `ipc_protocol_get_head_tail_index`, `ipc_protocol_pipe_cleanup`, `ipc_protocol_get_ipc_status`, `ipc_protocol_get_ap_exec_stage`, and `ipc_protocol_pm_dev_get_sleep_notification`. Core structures come from `iosm_ipc_protocol.h` and `iosm_ipc_protocol_ops.h`: `struct iosm_protocol`, `struct ipc_pipe`, `union ipc_mem_msg_entry`, `struct ipc_protocol_td`, and `struct ipc_rsp`. Ring indices and descriptor status fields are little-endian shared memory.

## Control Flow
Message preparation first reserves a free message entry with `ipc_protocol_free_msg_get`, fills type-specific fields, and returns the ring index for a response waiter. `ipc_protocol_msg_hp_update` advances the message head and signals the HPDA doorbell. Completion handling walks from `old_msg_tail` to modem-updated `msg_tail`, copies completion status into `rsp_ring`, completes waiters, and updates `old_msg_tail`. UL sends dequeue SKBs into TDs until the ring is full; UL processing validates the completed TD against the saved SKB DMA mapping. DL preparation allocates DMA-mapped SKBs for modem writes; DL processing validates mapping, size, and abort status before returning the received SKB.

## Dependencies
Depends on IOSM protocol shared-memory layout, PCIe DMA helpers, PM doorbell signaling, Linux SKB queues, completions, coherent DMA allocation, and endian conversion helpers. It calls `ipc_pm_signal_hpda_doorbell`, `ipc_pcie_alloc_skb`, and `ipc_pcie_kfree_skb`.

## Integration Points
Used by the IOSM IMEM/protocol layers to open and close pipes, send sleep and feature-set messages, post UL data, supply DL buffers, and harvest completed transfers. Pipe lifecycle is coupled to `struct ipc_pipe` state and modem-maintained `head_array`/`tail_array`.

## Risks
Ring full and out-of-range checks prevent obvious corruption, but correctness relies on precise shared-memory ordering with the modem. Descriptor cleanup frees only entries between current head and old tail, so stale ring indices can leak or double-free SKBs. Mapping validation assumes `IPC_CB(skb)->mapping` is always initialized by the caller. `ipc_protocol_ul_td_process` decrements `nr_of_queued_entries` before validating the descriptor and SKB pointer. Any endian or size-mask mismatch can break modem interoperability.

## Test/Build Signals
Build coverage requires `CONFIG_IOSM` and related IOSM objects. Useful tests include pipe open/close completion, UL ring wraparound, DL buffer refill and abort handling, cleanup with pending descriptors, and suspend/resume sleep-message paths. Runtime signals include `dev_err` messages for full message rings, invalid TD mappings, invalid DL sizes, and out-of-range `msg_tail`.
