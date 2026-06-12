# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_wq.h

## Purpose
This header defines the HINIC3 generic work queue object, SQ buffer descriptor layout, inline queue accounting helpers, and public WQ management functions.

## Important APIs and Data Structures
`struct hinic3_sq_bufdesc` describes a 16-byte SQ buffer descriptor with length and high/low DMA address fields. `struct hinic3_wq` contains the DMA-backed queue pages, unmasked `cons_idx` and `prod_idx`, depth, index mask, and CLA block physical/virtual addresses. Inline helpers compute used/free WQEBBs, reserve one WQEBB, advance consumer index, and fetch the first WQE page address.

## Control Flow
TX and RX code reserve WQEBBs by calling inline or exported helpers, fill descriptors at returned addresses, then ring doorbells. Completion paths call `hinic3_wq_put_wqebbs` after hardware reports consumed entries. Create/destroy/reset operations are implemented in `hinic3_wq.c`.

## Dependencies
The header includes Linux I/O helpers and `hinic3_queue_common.h`. It relies on queue page addressing and DMA address alignment definitions from common HINIC3 code.

## Integration Points
`hinic3_nic_io.h` embeds a WQ in every IO queue. `hinic3_tx.c` uses WQ accounting for transmit flow control and completion cleanup. `hinic3_rx.c` uses the page layout to program RQ WQEs. Firmware context setup consumes the physical addresses exposed by WQ helpers.

## Risks
WQ free-space accounting intentionally leaves one slot unused; callers that ignore this can overrun the ring. Indices are 16-bit unmasked counters, so queue depths and wrap behavior must remain compatible. Reserving WQEBBs mutates producer state before the descriptor is valid, making rollback discipline important.

## Test/Build Signals
Compile-time signals include consistent queue struct visibility. Runtime signals include no queue overfill, correct PI/CI wrap, successful descriptor lookup after wrap, and stable TX/RX under high queue occupancy.
