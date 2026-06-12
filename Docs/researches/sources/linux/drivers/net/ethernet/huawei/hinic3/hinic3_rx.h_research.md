# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_rx.h

## Purpose
This header defines HINIC3 RX descriptor formats, CQE bitfield accessors, RX queue software state, dynamic RX resource bundles, and public RX lifecycle/polling APIs.

## Important APIs and Data Structures
Bitfield macros decode CQE offload type, VLAN/length, checksum status, LRO segment count, and RXDONE. `struct hinic3_rq_cqe` mirrors hardware RX completion format. `struct hinic3_rq_wqe` mirrors the RQ WQE buffer and CQE address fields. `struct hinic3_rx_info` tracks the page_pool page and offset for one descriptor. `struct hinic3_rxq` stores queue ids, depths, stats, CQE and buffer arrays, page_pool, backing `hinic3_io_queue`, IRQ/NAPI config, DMA address, DIM state, and refill indexes. `struct hinic3_dyna_rxq_res` carries resources during queue reconfiguration.

## Control Flow
Callers allocate static RX queue wrappers, allocate dynamic queue resources, configure active queues by binding those resources to NIC IO RQs, then poll with `hinic3_rx_poll`. Teardown frees dynamic resources and finally queue wrappers.

## Dependencies
The header includes Linux bitfield, DIM, and netdevice headers. It references HINIC3 IO queues and IRQ configuration through pointers, so consumers must include the owning definitions where needed.

## Integration Points
`hinic3_rx.c` implements the declared APIs. Interrupt configuration code fills `irq_cfg` and uses `dim`. Netdev feature configuration controls how decoded CQE flags are applied during receive.

## Risks
The hardware descriptor layouts are ABI-sensitive and must stay exactly aligned with firmware expectations. CQE macro name `OFFOLAD` is misspelled but used consistently; changing it would affect all users. `buf_len_shift` assumes RX buffer length is a power of two.

## Test/Build Signals
Compile-time signals include correct structure visibility across RX and NIC device code. Runtime signals include correct CQE decoding, no descriptor layout mismatch, and proper RX queue resource ownership across reconfiguration and teardown.
