# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_dev.c

## Purpose

This file implements the `bng_re` module and auxiliary-bus device lifecycle. It allocates `struct bng_re_dev`, registers with the BNGE Ethernet auxiliary device, sets up chip/resource context, allocates and enables the RoCE firmware communication channel, allocates firmware rings/stat contexts, initializes firmware, exposes debugfs, and tears all of that down on remove or module exit.

## Important APIs/Data Structures

- Module metadata uses `BNG_RE_DESC` and registers an `auxiliary_driver` named `"rdma"` with ID `bng_en.rdma`.
- `struct bng_re_dev` is allocated via `ib_alloc_device(bng_re_dev, ibdev)`.
- `struct bng_re_en_dev_info` connects auxiliary driver data to the RDMA device and BNGE auxiliary device.
- `struct bng_re_chip_ctx` stores chip number, hardware stats size, HWRM interface version, and command timeout.
- `struct bng_re_ring_attr` describes CREQ/NQ ring allocation inputs passed to BNGE HWRM ring allocation.
- HWRM helper wrappers build `bnge_fw_msg` requests for version query, ring alloc/free, and stats context alloc/free.
- Flags `BNG_RE_FLAG_NETDEV_REGISTERED` and `BNG_RE_FLAG_RCFW_CHANNEL_EN` guard teardown stages.

## Control Flow

Module init registers the debugfs root, then registers the auxiliary driver. Probe allocates per-auxiliary `bng_re_en_dev_info`, stores it with `auxiliary_set_drvdata()`, then calls `bng_re_add_device()`. Device add allocates `bng_re_dev`, links it to the BNGE auxiliary device and netdev, and calls `bng_re_dev_init()`.

`bng_re_dev_init()` registers with BNGE, validates at least two MSI-X vectors, allocates chip/device attribute context, queries HWRM version, allocates RCFW command/CREQ queues, allocates the NQ record and copies MSI-X info, allocates the CREQ ring through BNGE HWRM, maps/enables the firmware channel with the selected vector and doorbell offset, queries RoCE device attributes through the slow-path layer, creates debugfs, allocates DMA stats memory, allocates a firmware stats context, initializes firmware, and finally marks the RCFW channel enabled.

Failure paths unwind in reverse order using labels: stats context, stats DMA memory, RCFW channel mapping/IRQ, firmware ring, NQ memory, RCFW queues, chip context, and BNGE registration. Remove calls `bng_re_dev_uninit()`, which removes debugfs, deinitializes firmware if enabled, frees stats context/memory, disables and frees firmware channel/ring state, frees NQ records, destroys chip context, unregisters from BNGE, and deallocates the IB device.

## Dependencies

The file depends on Linux modules, PCI, auxiliary bus, RDMA core device allocation, BNGE auxiliary APIs (`bnge_register_dev()`, `bnge_unregister_dev()`, `bnge_send_msg()`), BNGE HWRM command definitions, local resource/firmware/slow-path/debugfs headers, and local `bng_re` structures.

## Integration Points

This is the main integration point between the BNGE Ethernet function and the RDMA provider. It consumes MSI-X vectors and doorbell offsets from `bnge_auxr_dev`, uses BNGE HWRM messaging to allocate network-side rings and stats contexts, calls `bng_re_alloc_fw_channel()`, `bng_re_enable_fw_channel()`, `bng_re_get_dev_attr()`, and `bng_re_init_rcfw()`, and exposes the driver through the auxiliary bus. It does not register the `ib_device` with the RDMA core in the visible code; that may be expected in code outside this subset or still pending.

## Risks

Initialization order is fragile because later stages depend on BNGE registration, MSI-X state, chip context, RCFW queues, ring allocation, MMIO mappings, IRQ registration, and stats context allocation. The error paths need exact reverse cleanup; mistakes can leak HWRM rings, IRQs, DMA memory, or debugfs entries. The minimum MSI-X requirement is enforced early. HWRM response structures are stack-allocated and passed through BNGE messaging, so size and endian fields must match firmware definitions. The debugfs directory is created before stats allocation; failure after that goes through `disable_rcfw` without explicitly removing debugfs until full uninit, which may be a cleanup gap for partial init failures.

## Test/Build Signals

Build signals include successful compilation against BNGE headers and HWRM structures, plus linkage to `bng_fw`, `bng_res`, `bng_sp`, and `bng_debugfs`. Runtime signals include auxiliary probe success/failure, log messages for insufficient MSI-X vectors, HWRM version/ring/stats failures, RCFW allocation/enabling/init failures, and correct cleanup on probe failure and remove. Hardware or emulation with a matching BNGE auxiliary RDMA device is required for meaningful runtime validation.
