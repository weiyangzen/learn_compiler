# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_hem.c

## Purpose
This file manages HNS RoCE Hardware Entry Memory (HEM) and multi-hop base-address tables. It allocates, maps, reference-counts, finds, and releases hardware context/table memory, and constructs MTR base-address lists for buffers with direct or multi-hop addressing.

## Important APIs/Data Structures
- `hns_roce_check_whether_mhop()` determines whether a table type uses multi-hop addressing from device capabilities.
- `hns_roce_calc_hem_mhop()` computes L0/L1/L2 indexes and chunk sizing for a table/object.
- `hns_roce_table_get()`, `hns_roce_table_put()`, and `hns_roce_table_find()` manage per-object HEM chunks.
- `hns_roce_init_hem_table()`, `hns_roce_cleanup_hem_table()`, and `hns_roce_cleanup_hem()` initialize and tear down HEM arrays and BA tables.
- `hns_roce_hem_list_init()`, `hns_roce_hem_list_request()`, `hns_roce_hem_list_release()`, `hns_roce_hem_list_find_mtt()`, and `hns_roce_hem_list_calc_root_ba()` build MTR translation lists.
- Internal `struct hns_roce_hem_index`, `hns_roce_hem_item`, and `hns_roce_hem_head` track allocated chunks and BA-list hierarchy.

## Control Flow
For direct HEM tables, `hns_roce_table_get()` computes a chunk index, allocates a coherent HEM chunk if missing, calls `hr_dev->hw->set_hem()` with `HEM_HOP_STEP_DIRECT`, and reference-counts the chunk. Multi-hop tables calculate BA indexes, allocate missing L0/L1 BA chunks and bottom buffer/BT chunks, link DMA addresses into parent tables, and program hardware set steps for mapped context tables. Put paths decrement references, clear hardware HEM entries for mapped tables, free bottom chunks, and free parent BA chunks when no siblings remain. HEM list construction walks buffer regions, allocates middle/bottom BT pages, links them upward, allocates a root BA page, and records `root_ba` for hardware programming.

## Dependencies
The file depends on `hns_roce_device.h`, `hns_roce_hem.h`, and `hns_roce_common.h`. It uses coherent DMA allocation, kernel lists, refcounts, mutexes, device logging, and hardware callbacks `set_hem` and `clear_hem`. Table sizing depends heavily on `struct hns_roce_caps`.

## Integration Points
CQ, QP, MR, SRQ, EQ, and GMV code use HEM tables to back hardware contexts and translation pages. MTR creation uses the HEM-list APIs to build page/address tables for user and kernel buffers. Hardware-specific code consumes calculated BA addresses and set/clear steps.

## Risks
Index math is complex and capability-driven; wrong hop numbers, page sizes, or BT counts can produce out-of-range indexes or broken hardware translations. Cleanup must free parent BA pages only after all child chunks are gone. Some paths only program hardware for mapped context tables (`type < HEM_TYPE_MTT`), so callers must understand which HEM types require explicit set/clear. Large MTR construction loops include `cond_resched()`; removing it risks soft lockups on huge memory registrations.

## Test/Build Signals
Build signals include compatibility with DMA, list, refcount, and HNS capability definitions. Runtime tests should cover direct and 1/2/3-hop table allocation, repeated get/put refcounting, table lookup DMA offsets, cleanup after partial allocation failure, large MR/MTR registration, and device unload after QP/CQ/MR/SRQ resources have existed.
