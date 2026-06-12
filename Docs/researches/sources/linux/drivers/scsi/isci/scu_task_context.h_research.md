# Research: sources/linux/drivers/scsi/isci/scu_task_context.h

## Purpose
`scu_task_context.h` defines the SCU hardware task-context ABI and the command-word constants used to post, abort, dump, suspend, resume, and invalidate task or remote-node contexts. Request construction fills `struct scu_task_context` instances according to these layouts before posting them to hardware.

## Important APIs and Data Structures
Task-type enums define SSP/SMP task classes (`SCU_TASK_TYPE_IOREAD`, `IOWRITE`, `SMP_REQUEST`, `RAW_FRAME`, and others) and SATA task classes (`SCU_TASK_TYPE_DMA_IN`, `FPDMAQ_READ`, `PACKET_DMA_IN`, `SATA_RAW_FRAME`, `DMA_OUT`, `FPDMAQ_WRITE`, `PACKET_DMA_OUT`). Constants define context validity, task/RNC context type, command codes, task priorities, initiator/target mode, abort state, SATA direction, protocol types, and SCU context command encodings.

Protocol-specific layouts are `struct ssp_task_context`, `struct stp_task_context`, `struct smp_task_context`, and `struct primitive_task_context`, combined as `union protocol_context`. Data movement layouts are `struct scu_sgl_element`, `struct scu_sgl_element_pair`, and `struct transport_snapshot`.

`struct scu_task_context` is a packed 256-byte hardware structure with common control fields, remote-node index, protocol type, task index, abort/valid bits, command IU length, transfer length, protocol-specific context, command/response IU DMA addresses, task phase/status, SGL pairs, transport snapshots, and block-guard/DIF fields.

## Control Flow
The header has no executable flow. Runtime users construct command words with `MAKE_SCU_CONTEXT_COMMAND_TYPE()` and `MAKE_SCU_CONTEXT_COMMAND_REQUEST()`, post task contexts with `SCU_CONTEXT_COMMAND_REQUEST_TYPE_POST_TC`, abort with `SCU_CONTEXT_COMMAND_REQUEST_POST_TC_ABORT`, and control RNCs with `SCU_CONTEXT_COMMAND_POST_RNC_*` and `SCU_CONTEXT_COMMAND_POST_RNC_RESUME`.

`request.c` fills the task context differently by protocol: SSP I/O sets SSP protocol fields and command/response IU DMA addresses; SMP sets control-frame fields and command IU address from the mapped SMP request; STP/SATA sets FIS fields, task type, SATA direction, NCQ tag, and command buffer address. DIF helper code fills the block-guard section for read-strip and write-insert operations.

## Dependencies
The header is self-contained apart from integer types. Its definitions are consumed by `request.h`, `request.c`, and `remote_node_context.c`. It is coupled to SCU hardware documentation for exact offsets and to DMA/SGL construction code that assumes embedded SGL pair offsets inside `struct scu_task_context`.

## Integration Points
`struct isci_request` points at a task-context table entry and embeds additional SGL pairs after the two pairs present in the hardware task context. `request.c` computes DMA addresses for `sgl_pair_ab`, `sgl_pair_cd`, command IUs, response IUs, SSP/STP buffers, and extra SGL pairs using this layout. `remote_node_context.c` uses the RNC command constants from this header to post, invalidate, suspend, and resume remote-node contexts.

## Risks
This is a packed hardware ABI with many bitfields. Reordering fields, changing widths, or changing packing can make all SCU task posts invalid. `transfer_length_bytes` and SGL element lengths are 24-bit fields, so oversized transfers must be constrained elsewhere. SGL elements cannot cross a 4GB boundary per the comments. Command-word macros include misspelled names such as `SCU_CONTEXT_COMMAND_REQUST_POST_TC`, so users may rely on historical spelling. DIF fields require careful initialization because hardware reads reserved and snapshot-adjacent fields.

## Test and Build Signals
Build validation should cover all request constructors and remote-node context users. Runtime signals include correct task posting for SSP, SMP, STP/SATA, NCQ, ATAPI, and TMF requests; correct abort behavior after setting `tc->abort`; valid SGL chaining for multi-segment I/O; and successful DIF insert/strip when protection information is enabled. Hardware task-context dumps can validate field offsets, command IU addresses, SGL pairs, and block-guard settings.
