# Research: sources/linux/drivers/infiniband/hw/efa/efa_main.c

## Purpose
This file is the EFA PCI driver entry point and RDMA device registration layer. It binds Amazon EFA virtual-function PCI IDs, maps BARs, initializes the EFA communication/admin layer, configures interrupts and event queues, queries device capabilities, registers the `ib_device`, and tears everything down on remove or shutdown.

## Important APIs/Data Structures
- PCI IDs cover `0xefa0` through `0xefa3` Amazon VFs.
- `efa_pci_driver` registers `efa_probe()`, `efa_remove()`, and `efa_shutdown()`.
- `efa_dev_ops` is the RDMA core operation table connecting EFA verbs functions to the `ib_device`.
- `aenq_handlers` handles keep-alive AENQ events and logs unknown groups through `unimplemented_aenq_handler()`.
- IRQ helpers configure a management MSI-X vector and per-completion EQ MSI-X vectors.

## Control Flow
Probe runs in two stages. `efa_probe_device()` enables the PCI device, allocates `struct efa_dev`, requests register and memory BARs, maps the register BAR, initializes readless MMIO, resets and validates the device, enables MSI-X, requests the management IRQ, and initializes EFA admin queues. `efa_ib_device_add()` then queries device attributes, requests the doorbell BAR, applies hardware hints, enables AENQ groups, creates completion EQs, optionally reports host info, fills `ib_device` properties, installs RDMA ops, and calls `ib_register_device()`.

Interrupt flow is split. The management IRQ services admin completions and AENQ events. Completion IRQs feed EFA completion EQ handlers, which call `efa_process_eqe()`, resolve the CQ from `dev->cqs_xa`, and invoke the CQ completion callback.

Remove unregisters the IB device first, then destroys EQs, resets the device, destroys admin infrastructure, frees IRQs/MSI-X, unmaps BARs, destroys xarrays, deallocates the IB device, and disables PCI. Shutdown performs a reduced reset and IRQ teardown path.

## Dependencies
- Depends on Linux PCI, MSI-X, DMA, module, CPU mask, and RDMA core APIs.
- Depends on `efa.h` for `struct efa_dev`, resource wrappers, constants, and verbs declarations.
- Uses `efa_com_*` APIs for reset, version validation, MMIO read init, admin init, EQ init, attribute/hint retrieval, AENQ config, and host info.
- Uses `efa_common_defs.h` spec constants through host-info fields.

## Integration Points
- Supplies all EFA RDMA verbs to RDMA core through `efa_dev_ops`.
- Bridges hardware completion events to `struct efa_cq` instances stored in `dev->cqs_xa`.
- Pulls firmware limits into `dev->dev_attr`, which `efa_verbs.c` uses for validation and user ABI responses.
- Registers EFA-specific uverbs definitions exported by `efa_verbs.c`.

## Risks
- Probe unwind ordering is critical because IRQs, admin queues, BAR mappings, and RDMA registration depend on each other.
- Completion EQ callbacks race with CQ destruction; the code relies on xarray erase plus `synchronize_irq()` in CQ teardown.
- Doorbell BAR may be distinct from base BARs; region request/release logic must match `dev_attr.db_bar`.
- Host-info set failures are intentionally ignored, so telemetry features should not become required for probe success.

## Test/Build Signals
- Build signal: module registration and `ib_device_ops` entries must match available EFA verbs functions.
- Runtime signals include PCI probe success, `ib_register_device()` success, MSI-X vector allocation, AENQ keep-alive counter increments, and completion callbacks firing on active CQs.
- Probe failures log BAR availability, MMIO init, reset/version/DMA setup, MSI-X, IRQ, admin, EQ, and IB registration errors.
