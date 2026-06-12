# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_api_cmd.c

## Purpose
`hinic_hw_api_cmd.c` implements the hardware API command chain used by HiNIC to send DMA-backed commands to on-card management CPU destinations. It allocates a ring of API command cells, programs hardware chain registers, issues commands, and waits for writeback status.

## Important APIs/data structures
The public APIs are `hinic_api_cmd_write()`, `hinic_api_cmd_init()`, and `hinic_api_cmd_free()`. Core private objects are `struct hinic_api_cmd_chain`, `struct hinic_api_cmd_cell`, `struct hinic_api_cmd_cell_ctxt`, and `struct hinic_api_cmd_status` declared in the header. The implementation uses constants for 32 cells, 2 KiB command buffers, cell alignment, timeout, DMA attributes, and bitfield construction helpers.

## Control flow
Initialization creates a `HINIC_API_CMD_WRITE_TO_MGMT_CPU` chain, validates power-of-two cell count, allocates chain state, writeback status DMA memory, each cell DMA object, and each command buffer DMA object, links cells into a circular chain, then programs hardware status address, restart, control, cell count, and head address registers. A write command takes the chain semaphore, checks for space against hardware consumer index, prepares cell control and descriptor with XOR checksums and big-endian fields, copies command bytes into the DMA buffer, increments producer index, performs a write memory barrier, writes the producer index to hardware, advances `curr_node`, and polls writeback status until completion or timeout. Freeing cleans hardware state, destroys cells/buffers, and frees writeback status memory.

## Dependencies
The file depends on PCI DMA coherent allocation, jiffies/delay helpers, semaphores, byte-order and barrier primitives, CSR address macros from `hinic_hw_csr.h`, hardware register access from `hinic_hw_if.h`, and data structures/macros from `hinic_hw_api_cmd.h`.

## Integration points
Higher-level HiNIC hardware and management code can initialize the API command chains during hardware device setup, write commands to management CPU destinations through `hinic_api_cmd_write()`, and free chains during teardown. Hardware completion is observed through CSR status registers and DMA writeback status.

## Risks
The ring protocol is sensitive to producer/consumer index masking, power-of-two cell counts, DMA address programming, endian conversion, XOR checksum construction, and the write memory barrier before ringing hardware. Timeout paths dump chain registers but leave recovery to callers. Allocation unwind must free both cell and command DMA buffers. Unsupported chain types currently return errors; adding new types requires complete descriptor, data-size, allocation, and init handling.

## Test/build signals
Build signals include successful linkage with hardware CSR and interface helpers. Runtime signals include successful API chain initialization during device setup, management commands completing before `API_CMD_TIMEOUT`, no `API CMD chain is busy` messages under normal load, and clean teardown without DMA leaks.
