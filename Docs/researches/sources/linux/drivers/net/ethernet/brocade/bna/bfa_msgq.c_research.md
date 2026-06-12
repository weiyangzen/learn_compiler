# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_msgq.c

## Purpose

`bfa_msgq.c` implements the host-side firmware message queue transport. It manages DMA-backed command and response rings, mailbox doorbells, command-copy fallback, initialization with firmware, IOC lifecycle notifications, and class-based response dispatch.

## Important APIs/Data Structures

The exported APIs are `bfa_msgq_meminfo()`, `bfa_msgq_memclaim()`, `bfa_msgq_attach()`, `bfa_msgq_regisr()`, `bfa_msgq_cmd_post()`, and `bfa_msgq_rsp_copy()`. Internally it operates on `struct bfa_msgq_cmdq`, `struct bfa_msgq_rspq`, and `struct bfa_msgq_cmd_entry` from `bfa_msgq.h`. The command queue FSM handles `CMDQ_E_START`, `STOP`, `FAIL`, `POST`, `INIT_RESP`, and `DB_READY`; the response queue FSM handles analogous lifecycle plus response events. Firmware messages use `struct bfi_msgq_*` layouts from `bfi.h`.

## Control Flow

On IOC enabled notification, the module initializes a wait counter, starts both queue FSMs, and sends `BFI_MSGQ_H2I_INIT_REQ` through the IOC mailbox. Firmware init response advances both queues to ready states. `bfa_msgq_cmd_post()` copies a command into the command ring when space exists, invokes the command callback with `BFA_STATUS_OK`, and rings a producer-index doorbell. If no space is available, it queues the command on `pending_q`; later firmware consumer-index updates replay pending commands. Response producer-index updates walk response entries, dispatch by message class through `rsphdlr[mc]`, advance the consumer index, and ring a consumer-index doorbell. Firmware command-copy requests are serviced by mailbox chunks of `BFI_CMD_COPY_SZ`.

## Dependencies

The file depends on `bfi.h` for wire formats and opcodes, `bfa_msgq.h` for queue structures, and `bfa_ioc.h` for mailbox registration, mailbox queuing, IOC disable state, and IOC event notifications. It also uses BFA FSM and wait-counter helpers from the included support headers.

## Integration Points

`bna_enet.c` attaches MSGQ during IOCETH init, claims MSGQ DMA memory after common CEE/flash allocations, and registers `BFI_MC_ENET` responses with `bfa_msgq_regisr()`. ENET commands are posted through `bfa_msgq_cmd_post()`, and ENET responses arrive through the class callback. The queue sizes and element sizes must match `bfa_msgq.h` and `bfi.h`.

## Risks

Ring space math assumes power-of-two depths and one empty slot. Command callback invocation occurs after ring copy, not after firmware command completion, so callers must not treat it as firmware success. Unknown or unregistered response classes stop response processing at the current entry. The command-copy path exposes offsets and lengths supplied by firmware; it assumes firmware requests remain within the command DMA area.

## Test/Build Signals

Build signals are FSM declarations resolving and mailbox types matching `bfi.h`. Runtime signals include MSGQ init response, command queue doorbell acknowledgements, response callbacks for `BFI_MC_ENET`, correct pending-command drain under a full ring, and clean STOP/FAIL behavior that fails pending commands. Stress tests should vary ring wraparound, large multi-entry commands, IOC fail during doorbell wait, and missing response handlers.
