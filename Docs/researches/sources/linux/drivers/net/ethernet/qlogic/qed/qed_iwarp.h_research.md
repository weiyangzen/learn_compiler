# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_iwarp.h

## Purpose
`qed_iwarp.h` declares the QED core iWARP contract shared between the RDMA core implementation and its callers. It defines iWARP QP/endpoint/listener state, LL2 buffer bookkeeping, MPA fragment tracking, iWARP per-function state, and the public functions used to allocate, start, stop, and operate iWARP RDMA connections.

## Important APIs/Data Structures
- `enum qed_iwarp_qp_state` models the driver-visible QP states: idle, RTS, terminate, closing, and error. `qed_roce2iwarp_state()` maps generic RoCE-style QP states into this iWARP state model.
- `struct qed_iwarp_info` is embedded in RDMA per-function state and owns listener/endpoint/free endpoint lists, MPA buffer lists, iWARP locks, receive-window settings, MAC address, LL2 handles, MPA/RTR configuration, partial FPDU tracking, and temporary alignment buffers.
- `struct qed_iwarp_ep` represents one TCP/iWARP connection. It stores the attached QP, coherent endpoint memory, state, connection tuple, TCP/MPA mode, CIDs, MSS, MACs, passive SYN metadata, and upper-layer event callback context.
- `struct qed_iwarp_listener` records a listening tuple and callback for passive iWARP connection requests.
- `struct qed_iwarp_ll2_buff`, `struct qed_iwarp_ll2_mpa_buf`, and `struct qed_iwarp_fpdu` describe LL2 receive buffers, queued unaligned-MPA receive metadata, and partial FPDU reconstruction state.
- Public prototypes cover resource lifecycle (`qed_iwarp_alloc`, `qed_iwarp_setup`, `qed_iwarp_stop`, `qed_iwarp_resc_free`), hardware/init ramrods, QP lifecycle, CM operations, listen operations, RTR, and query.

## Control Flow
- Callers first allocate iWARP resources with `qed_iwarp_alloc()`, configure runtime state and LL2 with `qed_iwarp_setup()`, and initialize firmware ramrod data with `qed_iwarp_init_fw_ramrod()` during RDMA function start.
- QPs are created with `qed_iwarp_create_qp()`, transitioned through `qed_iwarp_modify_qp()`, queried through `qed_iwarp_query_qp()`, and destroyed with `qed_iwarp_destroy_qp()`/`qed_iwarp_fw_destroy()`.
- Active-side CM enters through `qed_iwarp_connect()`, which returns an endpoint context through `qed_iwarp_connect_out`. Passive-side CM enters through `qed_iwarp_create_listen()`, then later uses the endpoint context delivered by callbacks for `qed_iwarp_accept()` or `qed_iwarp_reject()`.
- `qed_iwarp_destroy_listen()` removes a listener handle, and `qed_iwarp_send_rtr()` drives explicit RTR signaling for enhanced MPA flows.
- Shutdown calls `qed_iwarp_stop()` for runtime teardown and `qed_iwarp_resc_free()` for memory/resource release.

## Dependencies
- Requires RDMA core/QED types such as `struct qed_hwfn`, `struct qed_ptt`, `struct qed_rdma_qp`, `struct qed_rdma_start_in_params`, `struct qed_rdma_create_qp_out_params`, and `struct qed_rdma_query_qp_out_params`.
- Uses firmware HSI types such as `struct iwarp_init_func_ramrod_data`, `struct iwarp_eqe_data_mpa_async_completion`, `struct iwarp_eqe_data_tcp_async_completion`, `struct unaligned_opaque_data`, `enum mpa_negotiation_mode`, `enum mpa_rtr_type`, and `enum tcp_connect_mode`.
- Uses Linux kernel list, spinlock, DMA address, Ethernet address length, and integer types.
- Depends on externally defined iWARP CM parameter structures and callback type (`qed_iwarp_connect_in/out`, `qed_iwarp_listen_in/out`, `qed_iwarp_accept_in`, `qed_iwarp_reject_in`, `qed_iwarp_send_rtr_in`, and `iwarp_event_handler`).

## Integration Points
- Included by the iWARP implementation file and by RDMA/QED code that needs to start iWARP, create QPs, or expose iWARP connection-management operations to qedr.
- `struct qed_iwarp_info` is part of `p_hwfn->p_rdma_info`, so its lists and LL2 handles are shared across allocation/setup, LL2 callbacks, async firmware events, and teardown.
- Endpoint/listener callbacks are the bridge from QED core firmware events to upper RDMA connection-management code.
- LL2 handle constants and buffer counts define queue sizing used when `qed_iwarp.c` acquires SYN, OOO, and MPA LL2 connections.

## Risks
- Header structures encode lifetime-sensitive ownership. `struct qed_iwarp_ep` can be linked on active or free lists and can point back into a QP, so callers must honor the implementation's locking and teardown expectations.
- `QED_MAX_PRIV_DATA_LEN` fixes the private data buffers at 512 bytes; callers must not pass larger private data than the implementation can copy into endpoint coherent memory.
- `QED_IWARP_PREALLOC_CNT` reserves 256 QP/CID slots for passive TCP setup, reducing reported max QP capacity and making resource sizing sensitive to this constant.
- LL2 sizing constants (`QED_IWARP_LL2_*`) directly affect receive pressure, OOO handling, and memory footprint.
- Several structs contain DMA addresses and raw pointers and are not self-validating; initialization order in the implementation is critical.

## Test/Build Signals
- Compile all users of this header with iWARP enabled to catch mismatches in firmware HSI structs, CM parameter structs, and callback signatures.
- Build configurations should validate that RDMA, LL2, firmware HSI, and Ethernet definitions are included before or with this header.
- Runtime tests should cover active and passive CM because both rely on endpoint/listener handles declared here.
- Stress tests should create more passive connection attempts than the preallocated endpoint count to verify expected failure handling rather than structure corruption.
- Private-data tests should cover empty, basic MPA, enhanced MPA, and near-maximum private data sizes.
