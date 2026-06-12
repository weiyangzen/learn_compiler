# Research: sources/linux/drivers/thunderbolt/nhi.c

## Purpose

`nhi.c` is the PCI driver for the Thunderbolt/USB4 Native Host Interface (NHI). It owns host-controller discovery, BAR mapping, DMA ring allocation and scheduling, interrupt delivery, firmware mailbox commands, power-management callbacks, reset handling, and connection-manager selection. The NHI is the local endpoint used by the rest of the Thunderbolt core to transmit and receive control and data frames through host-controller DMA rings.

## Important APIs and Data Structures

- Public ring API: `tb_ring_alloc_tx()`, `tb_ring_alloc_rx()`, `tb_ring_start()`, `tb_ring_stop()`, `tb_ring_free()`, `__tb_ring_enqueue()`, `tb_ring_poll()`, and `tb_ring_poll_complete()`.
- Firmware mailbox API: `nhi_mailbox_cmd()` and `nhi_mailbox_mode()`.
- Driver entry points: `nhi_probe()`, `nhi_remove()`, `nhi_init()`, and `nhi_unload()`.
- PM hooks in `nhi_pm_ops`: system suspend/resume/freeze/thaw/poweroff, complete, and runtime suspend/resume.
- Core state is held in `struct tb_nhi`: PCI device, MMIO base, hop count, TX/RX ring arrays, MSI-X ID allocator, quirk flags, operation callbacks, and state such as `going_away` and `iommu_dma_protection`.
- Per-ring state is held in `struct tb_ring`: hop ID, descriptor DMA memory, queue and in-flight lists, interrupt vector/IRQ, polling callback, ring flags, and lock-protected head/tail/running state.

## Control Flow

Probe starts by checking firmware image validity through the `IMR_VALID` property, enabling the PCI device, allocating and initializing `struct tb_nhi`, mapping BAR 0, reading `REG_CAPS` to determine hop count, allocating TX/RX ring pointer arrays, applying NHI quirks, checking IOMMU DMA protection, optionally resetting the host router, initializing interrupts, setting the DMA mask, enabling bus mastering, running optional platform-specific `nhi->ops->init`, selecting firmware or software connection manager, and finally adding the Thunderbolt domain.

Ring allocation creates a coherent descriptor array, optionally requests an MSI-X vector, reserves a valid hop ID, and records the ring in the NHI TX or RX array. `tb_ring_start()` programs descriptor base/count and options registers, enables E2E flow control if requested, then enables interrupts and marks the ring running. `__tb_ring_enqueue()` moves frames to the software queue and posts descriptors while space is available. Completion is handled either through MSI-X per-ring IRQs or shared MSI work; `ring_work()` collects completed descriptors, reposts queued descriptors, and invokes callbacks outside the spinlock. `tb_ring_stop()` disables hardware state, cancels queued/in-flight frames via workqueue callbacks, and waits for completion before free.

Interrupt flow differs by mode. With MSI-X, each active ring gets a vector and `ring_msix()` dispatches directly to `__ring_interrupt()`. With single MSI, `nhi_msi()` schedules `nhi_interrupt_work()`, which scans the TX, RX, and RX-overflow notification bitfields and dispatches to the corresponding ring.

Suspend/resume first delegates topology/domain state to `tb_domain_*()` helpers, then invokes optional NHI-specific hooks. Resume verifies PCI presence, reinitializes platform NHI state, reapplies interrupt throttling, and resumes the domain.

## Dependencies

- Linux PCI, DMA, interrupt, PM runtime, IOMMU, module, property, and workqueue primitives.
- `nhi_regs.h` for MMIO register offsets and bit definitions.
- `nhi.h` for mailbox enums, optional operation callbacks, and PCI IDs.
- `tb.h` for Thunderbolt domain, connection-manager, ring frame, and logging helpers.
- External Thunderbolt helpers such as `tb_domain_add()`, `tb_domain_remove()`, `tb_probe()`, `icm_probe()`, and domain PM routines.

## Integration Points

- Provides the ring transport used by the Thunderbolt control channel and tunneled paths.
- Chooses between firmware connection manager (`icm_probe()`) and software connection manager (`tb_probe()`), depending on ACPI native control and probe success.
- Stores the resulting `struct tb` in PCI driver data, linking the PCI NHI to domain-level switch and tunnel management.
- Exposes firmware mailbox operations used by higher-level flows to save/disconnect/authorize devices.
- Supplies platform operation callbacks through `driver_data` in the PCI ID table, notably `icl_nhi_ops` for Ice Lake and newer Intel controllers.

## Risks

- Ring lifecycle is concurrency-sensitive: ring state is protected by both `nhi->lock` and `ring->lock`, and callbacks run after locks are dropped. Incorrect ordering can race interrupt dispatch, stop/free, and callback reenqueue.
- Interrupt handling has hardware-specific auto-clear behavior; using the wrong quirk path can lose or duplicate ring interrupts.
- Hop ID allocation has reserved ranges and an E2E workaround for Falcon Ridge; regressions can collide with control paths.
- NHI reset is gated by capability version and the `host_reset` module parameter; reset timing or skipping reset can affect host router state.
- Runtime/system suspend depends on domain state and optional platform callbacks. A failure after domain suspend can leave hardware and topology state partially transitioned.
- IOMMU DMA protection detection is heuristic across the PCI segment, so it is a signal rather than direct proof for every adapter.

## Test and Build Signals

- Build coverage requires Thunderbolt/USB4 driver compilation with PCI, DMA, PM, and MSI/MSI-X support.
- Runtime signals include successful `thunderbolt` PCI probe, `total paths` debug output, domain registration, and no warnings for still-active rings during shutdown.
- Ring behavior is exercised by Thunderbolt control traffic, hotplug, tunneling setup, and teardown; RX overflow and inactive-ring warnings are important diagnostics.
- Suspend/resume and runtime PM should be tested with connected and disconnected devices, including systems using `icl_nhi_ops`.
- NVM and authorization flows indirectly validate mailbox and reset behavior when firmware commands complete without timeout or error.
