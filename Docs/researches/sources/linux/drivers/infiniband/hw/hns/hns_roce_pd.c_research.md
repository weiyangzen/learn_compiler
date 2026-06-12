# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_pd.c

## Purpose

`hns_roce_pd.c` manages protection-domain IDs, user access region (UAR) IDs, and XRC domain IDs for the HNS RoCE driver. It provides the RDMA core callbacks for PD and XRCD allocation/deallocation and helper initialization/allocation routines used during device and user-context setup.

## Important APIs/Data Structures

- `hns_roce_init_pd_table()` initializes `hr_dev->pd_ida` using `caps.num_pds` and `caps.reserved_pds`.
- `hns_roce_alloc_pd()` and `hns_roce_dealloc_pd()` allocate/free an IDA-backed PD number (`pdn`) and optionally return it to userspace.
- `hns_roce_init_uar_table()` initializes the UAR ID allocator.
- `hns_roce_uar_alloc()` allocates a logical UAR index, maps it to a physical UAR index, fills the BAR-backed PFN, and records the DWQE page base when direct WQE is supported.
- `hns_roce_init_xrcd_table()`, `hns_roce_alloc_xrcd()`, and `hns_roce_dealloc_xrcd()` manage XRC domain IDs.
- `struct hns_roce_ida` wraps an IDA with `min` and `max` allocation bounds derived from reserved resource ranges.

## Control Flow

PD allocation requests an ID in the allowed range, stores it in the embedded HNS PD object, and copies a `hns_roce_ib_alloc_pd_resp` to user data when called from userspace. If the copy fails, the ID is freed immediately. Deallocation simply frees the stored PD number.

UAR allocation takes an ID from the UAR range, computes a physical UAR index with wraparound when multiple physical UARs exist, stores BAR 2 PFN as the mmap base, and records BAR 4 as `dwqe_page` for direct-WQE capable devices.

XRCD allocation first verifies the device advertises XRC support, then allocates an ID in the XRCD range. Failures increment the XRCD DFX error counter. Deallocation frees the recorded XRCD number.

## Dependencies

This file uses Linux IDA allocation, PCI BAR resource helpers, RDMA user-data copy helpers, and HNS device structures from `hns_roce_device.h`. UAR allocation is consumed by `hns_roce_main.c` for private and per-user UAR setup, while PD/XRCD ops are installed into RDMA core through `hns_roce_main.c`.

## Integration Points

PD numbers are referenced by MR, QP, AH, and hardware context builders. UAR state feeds user mmap doorbell insertion and kernel doorbell register selection. XRCD IDs are consumed by XRC QP and SRQ creation paths. The reserved ranges configured by hardware capabilities keep firmware-owned resource IDs out of normal allocation.

## Risks

- Incorrect reserved range bounds would collide with firmware or special QPs/PDs.
- UAR physical index calculation must match BAR layout and device revision expectations.
- Userspace ABI depends on returning the PD number in the expected response structure.
- XRC allocation must remain feature-gated; otherwise RDMA core could expose unsupported XRCD objects.

## Test/Build Signals

Build should include configurations with and without XRC support. Runtime signals include successful repeated PD allocate/deallocate cycles, correct PDN returned to userspace, stable ucontext allocation/mmap behavior through UAR allocation, and XRCD allocation returning `-EOPNOTSUPP` when the capability flag is absent. Failure tests should verify IDA slots are returned after user-copy or allocation failures.
