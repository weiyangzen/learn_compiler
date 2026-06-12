# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_dev.h

## Purpose
- Declares the main Nitrox runtime data structures for queues, hardware description, interrupt vectors, SR-IOV state, and the device instance itself.

## Important APIs/Data Structures
- `struct nitrox_cmdq` models one DMA-backed hardware queue plus backlog/response lists and locks.
- `struct nitrox_hw` stores part naming, firmware versions, frequency, IDs, and core counts.
- `struct nitrox_stats`, `struct nitrox_q_vector`, `union mbox_msg`, `struct nitrox_vfdev`, and `struct nitrox_iov` capture stats, MSI-X state, mailbox payloads, and PF-managed VF state.
- `enum ndev_state` and `enum vf_mode` define readiness and PF/VF partitioning modes.
- `struct nitrox_device` is the top-level per-device anchor.
- Inline helpers `nitrox_read_csr()`, `nitrox_write_csr()`, `nitrox_ready()`, and `nitrox_vfdev_ready()` provide the common access surface.

## Control Flow
- Header-only; it primarily defines the mutable state consumed by probe, HAL configuration, request processing, ISR setup, debugfs, and SR-IOV support.

## Dependencies
- Includes DMA, interrupt, PCI, and interface-name kernel headers.

## Integration Points
- Every Nitrox source in this subset depends on `struct nitrox_device` and related queue/vector types.
- The mailbox union here is the protocol object shared with PF/VF mailbox logic outside this subset.

## Risks
- The device struct couples many subsystems tightly; layout changes ripple through queue management, HAL, ISR, and crypto code.
- Queue arrays (`aqmq[MAX_DEV_QUEUES]`) assume maximum sizing at compile time, while queue count is runtime-configurable.

## Test/Build Signals
- Build signal: all Nitrox compilation units depend on these type and helper definitions.
- Runtime signal: correct queue operation, interrupt dispatch, and SR-IOV state handling require this state model to remain consistent across the driver.
