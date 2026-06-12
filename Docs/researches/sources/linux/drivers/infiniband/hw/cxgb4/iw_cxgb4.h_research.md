# Research: sources/linux/drivers/infiniband/hw/cxgb4/iw_cxgb4.h

## Purpose

`iw_cxgb4.h` is the shared internal header for the Chelsio iw_cxgb4 RDMA driver. It centralizes includes, constants, core data structures, inline helpers, state enums, protocol definitions, and cross-file function prototypes used by connection management, CQ/QP/SRQ handling, memory registration, device integration, events, and resource allocation.

## Important APIs/Data Structures

- Resource management: `struct c4iw_id_table`, `struct c4iw_resource`, `struct c4iw_dev_ucontext`, and resource allocation prototypes.
- Device state: `struct c4iw_rdev`, `struct c4iw_dev`, `struct uld_ctx`, `enum db_state`, `enum c4iw_rdev_flags`, and stats/hardware queue descriptors.
- Firmware wait handling: `struct c4iw_wr_wait`, `c4iw_init_wr_wait()`, `c4iw_wait_for_reply()`, and `c4iw_ref_send_wait()`.
- RDMA objects: `struct c4iw_pd`, `struct c4iw_mr`, `struct c4iw_mw`, `struct c4iw_cq`, `struct c4iw_qp`, `struct c4iw_srq`, and `struct c4iw_ucontext`.
- MPA/CM state: MPA keys/flags, MPA v2 connection params, terminate message format, layer/error-code enums, `enum c4iw_ep_state`, endpoint flags/history, `struct c4iw_ep_common`, `struct c4iw_listen_ep`, and `struct c4iw_ep`.
- Conversion helpers: `to_c4iw_dev()`, `to_c4iw_pd()`, `to_c4iw_mr()`, `to_c4iw_cq()`, `to_c4iw_qp()`, `to_c4iw_srq()`, `to_ep()`, `to_listen_ep()`, QP state conversions, and TPT access conversion.
- Mmap helpers manage user context mmap entries and BAR/status-page flagging.

## Control Flow

The header itself does not own a runtime flow, but its inline helpers define important cross-file behavior. WR waits initialize completions, hold krefs around firmware requests, wait with `C4IW_WR_TO`, and mark the resource device fatal on timeout. Xarray lookup helpers return CQ/QP objects by ID. State conversion helpers translate between IB QP state and driver QP state. Access conversion maps IB access flags to firmware TPT permissions. Mmap helpers add and remove user mapping entries under context locks.

The endpoint and QP enums define the valid state names used by `cm.c`, QP code, event dispatch, timeout handling, and disconnect paths.

## Dependencies

The header pulls in Linux synchronization, memory, PCI/DMA, networking, timer, IO, workqueue, and byteorder headers; RDMA verbs, iWARP CM, netlink, portmap, and restrack headers; Chelsio `cxgb4`, ULD, L2T, ABI, and local `t4.h` declarations.

Because it is a broad internal header, changes here fan out to all listed source files and to other iw_cxgb4 files not part of this work item.

## Integration Points

- `cm.c` uses endpoint structures, MPA constants, CM prototypes, WR waits, QP references, and `c4iw_ofld_send()`.
- `cq.c` uses CQ/QP/SRQ structures, user context mmap helpers, MR invalidation, and CQ/refcount prototypes.
- `device.c` uses device/resource/stat structures, ULD context, WR logging, debugfs-visible object state, CM init/term, event handler prototypes, and resource pool prototypes.
- `ev.c` uses event dispatch prototypes, QP/CQ lookup helpers, and QP modification declarations.
- `id_table.c` implements the ID table declared here.
- `mem.c` uses MR/TPT structures, resource helpers, PBL pool prototypes, WR waits, fatal-error checks, and access conversion.

## Risks

- This header is a high-blast-radius contract. Field layout changes can affect RDMA object embedding, `container_of()` helpers, user ABI responses, debugfs dumpers, and firmware command construction.
- Inline `c4iw_wait_for_reply()` marks `T4_FATAL_ERROR` after timeout; any caller using `c4iw_ref_send_wait()` can transition the device into fatal state.
- Refcount helpers warn on zero krefs but still rely on callers to pair get/put operations correctly.
- Endpoint state and history enums are used for diagnostics and state-machine branches; renumbering can break debug interpretation and array indexing such as state-name tables.
- Mmap helpers manipulate shared user-context lists and keys; incorrect locking or key reuse can expose wrong DMA/BAR mappings.

## Test/Build Signals

- A full iw_cxgb4 build is the main signal for this header because it validates structure fields, prototypes, and inline helper signatures across compilation units.
- Runtime smoke should exercise firmware WR wait success, firmware WR timeout/fatal marking, QP/CQ lookup, mmap insert/remove for user CQs/QPs, and endpoint state conversions.
- ABI-sensitive tests should verify CQ creation responses, mmap keys, 32-byte/64-byte CQE compatibility, and RDMA object container conversions.
