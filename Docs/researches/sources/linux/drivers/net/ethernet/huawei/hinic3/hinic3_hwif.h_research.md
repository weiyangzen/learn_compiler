# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hwif.h

## Purpose
Declares the HINIC3 hardware-interface abstraction that wraps BAR bases, doorbell allocation, function attributes, MSI-X control, and function identity helpers.

## Important APIs/Data Structures
`enum hinic3_func_type` distinguishes PF/VF. `struct hinic3_db_area` tracks DB/DWQE page allocation with a bitmap and spinlock. `struct hinic3_func_attr` stores firmware-exposed function properties such as global function ID, VF offset, IRQ/SQ/AEQ/CEQ counts, PCI interface index, PPF index, and MSI-X flex enable. `struct hinic3_hwif` contains BAR bases, DB metadata, and attributes. Macros `HINIC3_IS_PF()` and `HINIC3_IS_VF()` are widely used.

## Control Flow
Consumers initialize the interface once through `hinic3_init_hwif()`, then use helper functions for register access, DB allocation, MSI-X masking, PF status, and identity queries. `hinic3_free_hwif()` releases the doorbell bitmap and object.

## Dependencies
Includes Linux build assertions and spinlock types. The implementation relies on CSR definitions, BAR mappings, and wait helpers.

## Integration Points
Nearly every file in this subset reads function IDs or PF/VF state through this header. NIC configuration commands use `hinic3_global_func_id()`, VF mailbox paths use `hinic3_pf_id_of_vf()`, and queue/IRQ setup uses MSI-X helpers.

## Risks
The static size assertion on `struct hinic3_func_attr` signals an ABI-sensitive layout. Callers assume HWIF is fully initialized before use; using helpers during partial init/uninit would dereference missing BAR state.

## Test/Build Signals
Build failure from `static_assert` or missing prototypes indicates interface drift. Runtime signals include correct PF/VF detection, vector counts, and DB allocation during netdev open.
