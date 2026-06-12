# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_txrx.h

## Purpose
`funeth_txrx.h` is the shared Tx/Rx queue contract for the Fungible Ethernet driver. It defines descriptor sizing constants, queue and IRQ state enums, per-queue software counters, Tx/Rx queue structures, buffer-cache structures, stats synchronization macros, doorbell helpers, and public queue/data-path function prototypes.

## Important APIs/Data Structures
- Descriptor constants include `FUNETH_SQE_SIZE`, `FUNETH_CQE_SIZE`, `FUNETH_MAX_GL_DESC`, `FUNETH_MAX_PKT_DESC`, `FUNETH_CQE_INFO_OFFSET`, `FUN_RX_TAILROOM`, and `FUN_XDP_HEADROOM`.
- Doorbell composition macros are `FUN_IRQ_CQ_DB()` and `FUN_IRQ_SQ_DB()`.
- Queue states are `FUN_QSTATE_DESTROYED`, `FUN_QSTATE_INIT_SW`, and `FUN_QSTATE_INIT_FULL`.
- IRQ states are `FUN_IRQ_INIT`, `FUN_IRQ_REQUESTED`, `FUN_IRQ_ENABLED`, and `FUN_IRQ_DISABLED`.
- `struct funeth_txq_stats` and `struct funeth_rxq_stats` define counters consumed by ethtool and netdev stats.
- `struct funeth_txq`, `struct funeth_rxq`, `struct funeth_rxbuf`, `struct funeth_rx_cache`, and `struct fun_irq` are the main shared runtime structures.
- `FUN_QSTAT_INC()` and `FUN_QSTAT_READ()` wrap `u64_stats_sync` updates and reads.
- Inline helpers `fun_tx_desc_addr()`, `fun_txq_wr_db()`, and `fun_irq_node()` are used by fast paths and setup code.

## Control Flow
This header mostly defines data layout and inline operations. Runtime state transitions follow the enum contract: queues can be absent, allocated in software only, or created on the device. IRQ objects move from initialized to requested/enabled and back through main-driver lifecycle code. Doorbell helpers encode interrupt coalescing and Tx tail positions used by NAPI and transmit paths.

## Dependencies
- Kernel netdevice, XDP, and `u64_stats_sync` APIs.
- Fungible descriptor and doorbell bit definitions from included driver-private headers through users of this header.
- BPF program pointer is forward-declared for Rx queue XDP attachment.

## Integration Points
- `funeth_tx.c` owns `struct funeth_txq` operations and Tx stats.
- `funeth_rx.c` owns `struct funeth_rxq`, Rx buffers, XDP RXQ state, and Rx stats.
- `funeth_main.c` allocates IRQs and queues using the prototypes and state enums.
- `funeth_ethtool.c` reads stat structures and queue counts.
- `funeth_trace.h` dereferences queue fields defined here.

## Risks
- Structure layout is performance-sensitive because fast-path fields are arranged by cacheline comments; careless changes can hurt throughput.
- Descriptor-size constants must match hardware ABI and allocation code.
- `FUNETH_TLS_SZ` affects maximum descriptor calculations only when TLS device support is enabled; mismatched config assumptions can under-reserve descriptors.
- Queue masks assume power-of-two depths validated elsewhere.
- Stats macros copy whole stat structs; adding non-counter fields would affect readers.

## Test/Build Signals
- Compile all users after any struct or prototype change.
- Traffic and queue-resize stress tests validate state transitions and ring masks.
- EtHTool stats output confirms counter layout remains coherent.
- Performance/regression tests should monitor Tx/Rx throughput after structure layout changes.
