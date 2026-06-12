# Research: sources/linux/drivers/infiniband/hw/hfi1/hfi.h

## Purpose

`hfi.h` is the central private header for the HFI1 driver. It defines core device, port, receive-context, packet, file, counter, link, and helper interfaces shared across the hardware driver, verbs path, user character device, firmware, interrupt, SDMA, IPoIB, and diagnostics code.

## Important APIs and Data Structures

- Capability macros such as `HFI1_CAP_KGET()`, `HFI1_CAP_UGET()`, and related mask helpers split kernel-visible and user-visible capability bits from `hfi1_cap_mask`.
- `struct hfi1_ctxtdata` represents a receive context and carries receive header/eager buffers, send context pointer, receive handlers, interrupt state, expected receive/TID queues, wait queue, shared-subcontext data, event flags, JKEY, context identity, and flow state.
- `struct hfi1_packet` is the normalized receive packet view used by receive handlers, storing header/payload pointers, RHF, QP, addressing, packet type, PKEY, service class/level, opcode, length, padding, and processing flags.
- `struct hfi1_pportdata` stores physical port state: link state, workqueues/work items, QSFP data, link widths/speeds, LID/PKEY/VL data, neighbor information, congestion-control state, counters, LED override state, and management/security flags.
- `struct hfi1_devdata` is the per-device root object and embeds `hfi1_ibdev` first. It owns PCI/MMIO mappings, char devices, send/receive contexts, SDMA state, locks, chip/ASIC shared state, event/status pages, firmware/platform config, counters, MSI-X data, function pointers for send paths, port array, device flags, user reference tracking, netdev/IPoIB state, and affinity data.
- `struct hfi1_filedata` is per-open user char-device state used by `file_ops.c`.
- The header declares major driver entry points such as `hfi1_init()`, context allocation/free routines, receive interrupt handlers, packet header helpers, PKEY checks, MTU helpers, device char-device creation/removal, PCIe helpers, platform config access, and global module parameters.

## Control Flow

As a header, control flow is mostly expressed through inline helpers and shared contracts. Receive contexts are allocated and initialized by `init.c`, then receive paths update head/tail/sequence state using helpers such as `hfi1_rcd_head()`, `hfi1_set_rcd_head()`, `hfi1_packet_present()`, `hfi1_seq_incr()`, and fast/slow handler selectors.

Packet parsing helpers extract fields from 16B headers and choose IB/OPA header views. Address helpers translate between LID formats and RDMA address attributes, while header construction helpers build 9B or 16B packet headers for transmit.

PKEY helpers implement ingress membership comparison and enforcement policy. They are called from receive/egress paths and from user context configuration to decide whether a PKEY is accepted, limited-member mismatched, or invalid.

Device/port accessor inlines convert between `ib_device`, `rvt_dev_info`, `hfi1_ibport`, `hfi1_pportdata`, and `hfi1_devdata`, preserving the driver's layering around the RDMA core.

## Dependencies

`hfi.h` includes Linux PCI, DMA, locking, workqueue, cdev, completion, kref, xarray, rhashtable, I2C, and scheduler headers, plus RDMA/OPA headers and many local HFI1 headers (`chip_registers.h`, `common.h`, `opfn.h`, `verbs.h`, `pio.h`, `chip.h`, `mad.h`, `qsfp.h`, `platform.h`, `affinity.h`, `msix.h`). Most HFI1 C files depend on this header for shared state layout and prototypes.

## Integration Points

- `init.c` allocates and frees `hfi1_devdata`, `hfi1_pportdata`, and `hfi1_ctxtdata`, and implements many prototypes declared here.
- `file_ops.c` consumes `hfi1_filedata`, mmap/status/event layout, context flags, JKEY/PKEY helpers, and char-device prototypes.
- `firmware.c` uses `hfi1_devdata` firmware/platform fields and exposes prototypes for platform and firmware consumers.
- `intr.c`, receive paths, SDMA paths, verbs, and IPoIB all use context, packet, port, and device structures from this header.
- Userspace-visible behavior is indirectly controlled through constants for device minors, default receive header/eager sizes, status/event layout, and capability masking.

## Risks

- This header is a high-coupling point. Field layout changes in `hfi1_devdata`, `hfi1_ctxtdata`, or `hfi1_pportdata` can break assumptions across many C files.
- Several fields are deliberately updated locklessly or atomically, such as context interrupt handler pointers; replacements must always be valid and ordered enough for interrupt context.
- Inline helpers encode hardware bitfields for packet headers, PKEY membership, and receive queues; small mask/shift mistakes would create wire-format or security bugs.
- User-mapped status/event/context data structures must remain consistent with `file_ops.c` mmap cookies and userspace ABI expectations.
- The header mixes kernel, user, firmware, netdev, and verbs concerns, so adding dependencies can easily create include cycles or build-order regressions.

## Test and Build Signals

- Full HFI1 compile coverage is the primary signal because nearly every driver file includes this header.
- Sparse/lockdep-style checks are useful for pointer annotations, RCU accessors, atomic/refcount paths, and lockless handler updates.
- Runtime signals include successful context allocation, receive interrupt processing, packet parsing for 9B/16B traffic, PKEY enforcement, user mmap/ioctl compatibility, and correct probe/remove lifecycle.
