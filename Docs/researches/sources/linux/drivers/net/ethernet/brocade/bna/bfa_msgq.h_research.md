# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_msgq.h

## Purpose

`bfa_msgq.h` declares the MSGQ module interface and host-side data structures for firmware command and response rings. It is the contract used by driver modules that need to allocate MSGQ memory, attach MSGQ to an IOC, register response handlers, and post firmware commands.

## Important APIs/Data Structures

Key macros are `BFA_MSGQ_FREE_CNT()`, `BFA_MSGQ_INDX_ADD()`, `BFA_MSGQ_CMDQ_NUM_ENTRY`, `BFA_MSGQ_CMDQ_SIZE`, `BFA_MSGQ_RSPQ_NUM_ENTRY`, `BFA_MSGQ_RSPQ_SIZE`, and `bfa_msgq_cmd_set()`. `struct bfa_msgq_cmd_entry` packages one outbound message header, size, callback, and list node. `struct bfa_msgq_cmdq` tracks command ring producer/consumer indexes, DMA address, mailbox doorbell, command-copy state, and pending command list. `struct bfa_msgq_rspq` tracks response ring indexes, DMA address, doorbell, and a response handler table indexed by `BFI_MC_MAX`. `struct bfa_msgq` groups command and response queues, init wait counter, init mailbox, IOC notifier, and IOC pointer.

## Control Flow

Consumers allocate the size returned by `bfa_msgq_meminfo()`, claim it with `bfa_msgq_memclaim()`, attach with `bfa_msgq_attach()`, register message-class handlers with `bfa_msgq_regisr()`, and post commands using `bfa_msgq_cmd_post()`. The header itself does not implement flow, but its fields drive the FSMs in `bfa_msgq.c`.

## Dependencies

The header includes `bfa_defs.h`, `bfi.h`, `bfa_ioc.h`, and `bfa_cs.h`. It depends on `struct bfi_msgq_mhdr`, `BFI_MSGQ_CMD_ENTRY_SIZE`, `BFI_MSGQ_RSP_ENTRY_SIZE`, `BFI_MC_MAX`, `struct bfa_dma`, `struct bfa_mbox_cmd`, IOC notification types, list nodes, and BFA wait-counter/FSM infrastructure.

## Integration Points

`bna_enet.c` owns a `struct bfa_msgq` inside `struct bna` and registers ENET firmware responses through this interface. `bfi.h` defines the wire-format queue entries that the DMA buffers carry. The command and response ring depths here must remain consistent with firmware expectations in `bfi_msgq_cfg_req`.

## Risks

Queue index macros assume ring depths are powers of two. The response handler table has no registration-time bounds check in the header contract. `bfa_msgq_cmd_set()` only sets metadata; callers must ensure `msg_hdr->num_entries` and `msg_size` agree. Incorrect DMA memory sizing or alignment can corrupt adjacent common-module memory because MSGQ is often carved from a shared DMA allocation.

## Test/Build Signals

Compile-time signals include all users seeing matching prototypes and structure fields. Runtime validation should confirm `bfa_msgq_meminfo()` is enough for both rings, command posting wraps indexes correctly, response handlers dispatch by class, and IOC stop/fail events leave no pending command with a stale callback.
