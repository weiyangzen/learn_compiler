# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_io.h

## Purpose

This header defines the HiNIC function-to-IO state container, doorbell allocation constants and types, NIC configuration cache, WQ page-size command payload, and exported IO lifecycle APIs.

## Important APIs/Data Structures

- `struct hinic_func_to_io` aggregates HWIF/HWDEV pointers, global QPN, CEQs, WQ allocator, SQ/RQ WQ arrays, QPs, queue depths, doorbell state, CI DMA base, CMDQs, VF state pointers, link status, and NIC config.
- `struct hinic_free_db_area` tracks available doorbell page indices and positions under a semaphore.
- `struct hinic_nic_cfg` caches pause/autoneg settings under a mutex.
- `struct hinic_wq_page_size` is the management payload for setting per-function WQ page size.
- Exported APIs initialize/free IO, create/destroy QPs, and set WQ page size.

## Control Flow

- Device `ifup` sets `func_to_io->hwdev`, queue depths, and global QPN, then calls `hinic_io_init` and `hinic_io_create_qps`.
- `hinic_io_init` fills fields declared here, including CEQs, WQs, DB base, CMDQ DB areas, and CMDQs.
- `hinic_io_create_qps` populates the QP, WQ, doorbell, and CI fields.
- `hinic_io_free` and `hinic_io_destroy_qps` release resources in reverse.

## Dependencies

- Includes HWIF, EQ, WQ, CMDQ, and QP headers.
- Uses Linux PCI, semaphore, sizes, and type declarations.
- Embedded in `struct hinic_hwdev` from the device header.

## Integration Points

- CMDQ doorbell areas are reserved through `cmdq_db_area`.
- CEQs inside this struct deliver CMDQ and data-path completions.
- SQ/RQ arrays are exposed through hardware-device queue accessors.
- VF and link/NIC config fields support higher-level port and SR-IOV code that shares this IO container.

## Risks

- `HINIC_DB_MAX_AREAS` derives from a 4 MB BAR divided into 4 KB pages; doorbell allocator correctness depends on this being a power-of-two ring size.
- Queue depth and max-QP fields are trusted by allocation, context programming, and accessor paths.
- `cmdq_db_area` is indexed by command queue type, so enum changes must stay aligned.
- The structure mixes data-path resources and administrative state, increasing teardown-order sensitivity.

## Test/Build Signals

- Build signal: any user of `struct hinic_func_to_io` must include all dependent queue and command structures successfully.
- Initialization signal: after `hinic_io_init`, CEQs, WQs, DB base, CMDQs, and WQ page size should be valid.
- Runtime signal: after QP creation, `qps`, `sq_wq`, `rq_wq`, `sq_db`, and CI base fields should be populated consistently.
