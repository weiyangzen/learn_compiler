# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_hem.h

## Purpose
This header defines HNS RoCE HEM table types, multi-hop addressing helpers, core HEM structures, and public HEM/MTR list APIs.

## Important APIs/Data Structures
- HEM type enum separates mapped context tables (`QPC`, `MTPT`, `CQC`, `SRQC`, `SCCC`, timers, `GMV`) from translation/buffer table types (`MTT`, `CQE`, `SRQWQE`, `IDX`, `IRRL`, `TRRL`).
- `HEM_HOP_STEP_DIRECT` marks direct hardware programming.
- `check_whether_bt_num_1/2/3()` encode how table type and hop number map to base-address table depth.
- `struct hns_roce_hem` stores one coherent HEM chunk, DMA address, size, and refcount.
- `struct hns_roce_hem_mhop` carries hop count, buffer/BT chunk sizes, L0 capacity, and calculated L0/L1/L2 indexes.
- Prototypes expose table get/put/find/init/cleanup and HEM-list construction/release/find helpers.

## Control Flow
The header is declarative but its macros determine branching in `hns_roce_hem.c`: mapped context tables and MTT-style tables interpret hop numbers differently, producing one, two, or three levels of BA table management.

## Dependencies
The declarations require `struct hns_roce_dev`, `struct hns_roce_hem_table`, `struct hns_roce_hem_list`, and `struct hns_roce_buf_region` from `hns_roce_device.h`. They also rely on constants such as `HNS_ROCE_HOP_NUM_0`.

## Integration Points
Resource modules call these APIs when allocating hardware context memory or building memory translation lists. Hardware-specific code receives set/clear requests based on HEM type and step indexes.

## Risks
The hop-depth macros are a compact hardware contract; changing their conditions would alter allocation topology for many resource types. The type enum ordering matters because implementation code uses `type < HEM_TYPE_MTT` to distinguish mapped context tables from translation tables.

## Test/Build Signals
Build validation confirms shared type visibility. Runtime validation comes through HEM allocation for all enabled resource types, especially devices configured with different hop numbers and table page sizes.
