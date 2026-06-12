# Research: sources/linux/drivers/infiniband/sw/siw/siw.h

## Purpose
`siw.h` is the central private header for the Software iWARP driver. It defines the driver limits, device capabilities, RDMA object wrappers, queue-pair runtime state, RX/TX protocol state machines, memory registration objects, queue helpers, CRC helpers, debug macros, and internal function prototypes used by the SIW implementation files.

## Important APIs/Data Structures
- `struct siw_device` embeds `struct ib_device`, exposes static SIW capability limits, owns QP and memory xarrays, and tracks live QP/CQ/PD/MR/SRQ/context counts.
- `struct siw_mem`, `struct siw_mr`, `struct siw_umem`, and `struct siw_pbl` model registered memory, user-pinned pages, fast-register page lists, STag validity, access rights, and protection-domain ownership.
- `struct siw_qp` is the main runtime object: it embeds `struct ib_qp`, state locks, CQs, optional SRQ, socket/CEP association, send/receive queues, ORQ/IRQ read queues, active TX/RX contexts, and mmap entries.
- `struct siw_iwarp_tx`, `struct siw_rx_stream`, and `struct siw_rx_fpdu` hold per-QP MPA/DDP/RDMAP transmit and receive progress, including CRC, DDP MSN, staged FPDU parsing, and partial-payload offsets.
- `struct siw_cq` and `struct siw_srq` wrap completion and shared receive queues, including user mmap state and notification metadata.
- Inline helpers such as `to_siw_qp()`, `to_siw_cq()`, `siw_qp_id2obj()`, `sq_get_next()`, `orq_get_free()`, `irq_alloc_free()`, and CRC wrappers are shared across verbs, QP, RX, TX, CM, and memory code.

## Control Flow
The header shapes the driver flow rather than executing it directly. RDMA core objects are converted to SIW-private wrappers with `container_of()` helpers. QP lookup and memory lookup use xarray IDs with RCU and kref protection. Send processing pulls valid SQEs with `sq_get_next()`, may fence against ORQ state, and uses IRQ entries for inbound read responses. Receive processing switches between tagged and untagged FPDU contexts with `set_rx_fpdu_context()`, then calls opcode-specific handlers declared here. Completion code reaps CQEs via `siw_reap_cqe()` and flushes queues through the declared flush functions.

## Dependencies
This header depends on RDMA core verbs and restrack types, the SIW user ABI, socket/skbuff support, CRC32C helpers, unaligned access helpers, and `iwarp.h` protocol definitions. It assumes `SIW_MAX_SGE`, `SIW_MAX_INLINE`, `struct siw_sqe`, `struct siw_rqe`, `struct siw_cqe`, and related ABI fields are available through `rdma/siw-abi.h`.

## Integration Points
`siw_main.c` consumes `struct siw_device` and registers `ib_device_ops`. `siw_verbs.c` allocates and maps QP/CQ/SRQ/MR objects defined here. `siw_qp.c`, `siw_qp_rx.c`, and `siw_qp_tx.c` use the QP, TX, RX, ORQ, IRQ, and CQ helper APIs. `siw_cm.c` binds sockets and connection endpoints to `struct siw_qp`. `siw_mem.c` implements the memory APIs declared in `siw_mem.h` against the memory structures defined here.

## Risks
The header centralizes lock and lifetime assumptions: xarray lookup increments krefs, queue entries become visible through flag writes, and CQ/SQ/RQ producers rely on memory barriers before setting valid flags. QP state spans sockets, workqueues, TX threads, and user mmapped queues, so field semantics must remain stable across many files. Several limits are compile-time constants; changing them can affect mmap ABI sizes, queue wrap behavior, and resource accounting. CRC helper misuse can break MPA interoperability because SIW computes CRC over exact FPDU bytes.

## Test/Build Signals
Build signals include all SIW objects compiling against RDMA core and `rdma/siw-abi.h`, with no type drift in embedded base objects. Runtime signals include successful QP/MR xarray lookup, correct queue wrap on power-of-two sizes, CQ notification delivery, CRC negotiation paths, and clean QP destruction without leaked krefs or outstanding queue memory.
