# Research: sources/linux/drivers/scsi/be2iscsi/be.h

## Purpose

`be.h` defines common BladeEngine/be2iscsi controller primitives: DMA memory descriptors, generic queue state, interrupt/MCC controller objects, MCC tag state, bitfield access helpers, endian conversion helpers, and shared constants. It is the low-level infrastructure header used by command and main-driver code.

## Important APIs/Data Structures

- `struct be_dma_mem` carries a kernel virtual address, DMA address, and size.
- `struct be_queue_info` describes a hardware ring: backing DMA memory, length, entry size, ID, head/tail indexes, created flag, and used count.
- Queue helpers include `MODULO()`, `index_inc()`, `queue_head_node()`, `queue_get_wrb()`, `queue_tail_node()`, `queue_head_inc()`, and `queue_tail_inc()`.
- `struct be_eq_obj`, `struct be_mcc_obj`, and `struct be_ctrl_info` hold event queue, mailbox command queue, mailbox memory, PCI BAR pointers, locks, wait queues, tag arrays, and tag state.
- AMAP helpers (`AMAP_SET_BITS`, `AMAP_GET_BITS`) write/read firmware bitfield structures.
- `be_dws_cpu_to_le()` and `be_dws_le_to_cpu()` convert DWORD arrays for big-endian hosts.

## Control Flow

The header itself does not execute a driver flow, but its inline helpers define ring movement and firmware-request preparation. Queue users access the current head or tail node, fill or consume an entry, and wrap indexes through a power-of-two mask. Command builders use AMAP helpers to populate packed firmware contexts before mailbox submission. MCC users update tag state and wait queues through the objects declared here and implemented in `be_cmds.c`.

## Dependencies

It includes PCI, VLAN, and IRQ poll kernel headers, then includes the local `be_cmds.h` after defining core queue/control types. It assumes `struct beiscsi_hba` and related driver-private types are declared elsewhere, notably in `be_main.h`.

## Integration Points

`be_cmds.c` uses this header for queue indexing, mailbox memory, tag state, and AMAP helpers. `be_iscsi.c` indirectly uses the command and controller state through `be_iscsi.h` and `be_main.h`. Hardware integration occurs through `csr`, `db`, and `pcicfg` MMIO/PCI config pointers in `struct be_ctrl_info`.

## Risks

- `MODULO()` assumes queue lengths are powers of two and only warns if they are not; incorrect lengths would produce bad wrapping.
- Pointer arithmetic on `void *` is a GNU C extension relied on by queue helpers.
- AMAP bitfield macros depend on packed firmware layout definitions in `be_cmds.h`; layout drift would corrupt mailbox commands.
- Big-endian handling is conditional and must cover every firmware-visible DWORD buffer consistently.

## Test/Build Signals

Build signals include no type-ordering regressions between `be.h` and `be_cmds.h`, and no endian-warning regressions. Runtime signals include correct queue wrap under load, successful MCC tag allocation/free cycles, and valid firmware responses to AMAP-populated queue-create commands.
