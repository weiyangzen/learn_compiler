# Research: sources/linux/drivers/infiniband/hw/irdma/main.h

## Purpose
`main.h` is the central OS-facing IRDMA header for this subset. It aggregates Linux networking, PCI, workqueue, RDMA core, and local driver headers; defines initialization states and driver constants; declares the major RF/device/queue structures; provides conversion and bitmap-resource helpers; and declares common APIs shared across hardware, interface, CM, verbs, and notifier code.

## Important APIs/Data Structures
- `enum init_completion_state` defines control/runtime initialization milestones used by cleanup paths.
- `struct irdma_pci_f` is the hardware/control-plane function object containing `irdma_sc_dev`, hardware MMIO, CQP/CCQ/AEQ/CEQ resources, HMC/PBLE resources, MSI-X state, bitmaps, tables, and generation ops.
- `struct irdma_device` embeds `struct ib_device` and holds netdev, VSI, CM, protocol mode, and runtime state.
- Queue/resource wrappers include `struct irdma_cqp`, `struct irdma_cqp_request`, `struct irdma_ccq`, `struct irdma_ceq`, `struct irdma_aeq`, and `struct irdma_msix_vector`.
- Inline helpers convert RDMA core objects to IRDMA wrappers and allocate/free bitmap resources under `rf->rsrc_lock`.

## Control Flow
The header establishes state-machine values consumed by `hw.c` and probe/remove paths. Inline allocation searches from a rotating `next` index, wraps to the first zero bit if needed, sets the bit under lock, and returns the allocated id. Free clears the bit under the same lock. Container helpers provide fast downcasts for verbs callbacks and shared-code callbacks.

## Dependencies
This header intentionally depends on many local headers in the listed set (`osdep.h`, `hmc.h`, `protos.h`, `pble.h`, `irdma.h` through included headers) and many external local headers not in this work item (`defs.h`, `type.h`, `ws.h`, `cm.h`, `verbs.h`, `user.h`, `puda.h`). It also depends on Linux networking, auxiliary bus, PCI, and RDMA core APIs.

## Integration Points
All listed implementation files include or rely on `main.h` except lower-level hardware/HMC/PBLE files that include narrower headers. Generation interface files fill `irdma_pci_f`; `hw.c` consumes it for control/runtime setup; `main.c` uses exported auxiliary driver declarations; verbs and CM paths use the declared APIs and wrapper structures.

## Risks
`struct irdma_pci_f` is a dense ownership object with many lifetime domains; incorrect initialization or cleanup state can leak DMA, workqueues, interrupts, or tables. The inline bitmap allocator assumes resource arrays and maxima are valid and lock initialized. Header changes have high blast radius because most driver files include it.

## Test/Build Signals
Build signals include include-order issues, incomplete types, and prototype drift. Runtime signals include successful control/runtime init transitions, resource allocation/free behavior under stress, correct object downcasts in verbs callbacks, and balanced cleanup using `init_completion_state`.
