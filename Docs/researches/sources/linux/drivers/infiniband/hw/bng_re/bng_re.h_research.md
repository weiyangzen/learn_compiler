# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_re.h

## Purpose

This header defines the central `bng_re` driver identity, top-level device object, NQ records, auxiliary-device linkage, and ring allocation attributes shared across the Broadcom next-generation RoCE driver.

## Important APIs/Data Structures

- `BNG_RE_ADEV_NAME` is `"bng_en"` and combines with `.rdma` in the auxiliary ID table.
- `BNG_RE_DESC` is the module description string.
- `rdev_to_dev()` converts `struct bng_re_dev *` to the embedded `ibdev.dev`.
- MSI-X constants define minimum and maximum RoCE vectors and reserve index 0 for CREQ/NQ use.
- `struct bng_re_nq_db` stores NQ register/doorbell info.
- `struct bng_re_nq` describes notification queue state, including PCI device, resource pointer, queue memory, doorbell, ring ID, MSI-X vector, CPU mask, tasklet, request state, budget/load, and CQN workqueue.
- `struct bng_re_nq_record` stores BNGE MSI-X entries, an array of NQs, the vector count, and a load mutex.
- `struct bng_re_en_dev_info` links an auxiliary device to the `bng_re_dev`.
- `struct bng_re_ring_attr` describes DMA pages, ring type, depth, logical ring ID, and interrupt mode for HWRM ring allocation.
- `struct bng_re_dev` embeds `struct ib_device` and owns netdev/auxiliary links, chip context, resource context, RCFW channel, NQ records, device attributes, debugfs root, and stats context.

## Control Flow

The header has no executable control flow. Its structures are populated during `bng_re_dev_init()`: auxiliary/netdev pointers are assigned at allocation, chip/resource/firmware fields are initialized during probe, and flags track whether BNGE registration and RCFW channel setup reached cleanup-required states.

## Dependencies

The header includes `bng_res.h` and therefore depends on firmware/resource data structures. It also uses BNGE constants such as `BNGE_MAX_ROCE_MSIX` and types such as `struct bnge_msix_info` and `struct bnge_auxr_dev`, which are provided through include ordering in implementation files.

## Integration Points

All local implementation files use `struct bng_re_dev` as the main driver object. `bng_dev.c` owns lifecycle transitions, `bng_debugfs.c` stores per-device debugfs roots in it, `bng_fw.c` consumes the embedded RCFW context, and `bng_res.c` initializes the embedded resource context indirectly through lifecycle setup.

## Risks

Because the header relies on BNGE types/constants without including all BNGE headers directly, include ordering is important. The `bng_re_dev` object combines RDMA core state, BNGE auxiliary state, firmware channel state, and debugfs/stat state, so teardown code must honor flag-protected partial initialization. NQ structures are defined more broadly than this subset initializes, suggesting future or external code must keep NQ and CREQ vector ownership consistent.

## Test/Build Signals

Build signals include successful compilation of all local objects with consistent structure definitions and BNGE include ordering. Runtime signals include successful auxiliary probe allocation, correct access to embedded `ibdev`, valid stats/debugfs fields during cleanup, and absence of use-after-free during device removal.
