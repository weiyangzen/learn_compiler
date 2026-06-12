# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_pd.c

## Purpose
This file owns protection domain allocation for MTHCA. It assigns PD numbers, initializes per-PD special-QP accounting, and creates a privileged no-translation MR for kernel/internal domains.

## Important APIs and Data Structures
The public functions are `mthca_pd_alloc()`, `mthca_pd_free()`, `mthca_init_pd_table()`, and `mthca_cleanup_pd_table()`. They operate on `struct mthca_pd`, especially `pd_num`, `privileged`, `sqp_count`, and `ntmr`.

## Control Flow
Initialization creates an allocator sized by `dev->limits.num_pds` with reserved PDs skipped. Allocation sets the privileged flag, resets `sqp_count`, takes a PD number, and for privileged PDs allocates `ntmr` with local read/write access via `mthca_mr_alloc_notrans()`. Freeing releases the privileged MR first and then returns the PD number.

## Dependencies
The file depends on `mthca_dev.h` for allocator state and limits, and on MR flags/functions declared through the MTHCA provider/device headers.

## Integration Points
`mthca_provider.c` wraps these functions for `alloc_pd` and `dealloc_pd`. QP special queue pairs increment `sqp_count`, while MLX header construction uses `pd->ntmr` as the lkey for generated headers on privileged PDs.

## Risks
Failure to free the no-translation MR leaks an MPT entry. Privileged PDs are assumed to have an initialized `ntmr`; using an unprivileged PD where kernel MLX headers require `ntmr` would fail. The cleanup comment notes no active-allocation check.

## Test and Build Signals
Build coverage is through provider PD verbs. Runtime tests should allocate/deallocate user and kernel PDs, create special QPs on privileged PDs, and verify no MPT allocator leaks after PD teardown.
