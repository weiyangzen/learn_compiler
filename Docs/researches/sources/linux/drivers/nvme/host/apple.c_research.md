# Research: sources/linux/drivers/nvme/host/apple.c

## Purpose
`apple.c` is the NVMe host driver for Apple ANS2 controllers. It manages Apple-specific RTKit firmware, SART DMA permissions, NVMMU transaction control blocks, queue setup, blk-mq integration, reset/shutdown, and NVMe core registration.

## Important APIs/Data Structures
- `struct apple_nvme` is the controller state, including MMIO regions, RTKit/SART/reset handles, DMA pools, blk-mq tag sets, NVMe ctrl, admin/IO queues, IRQ, and lock.
- `struct apple_nvme_queue` stores SQ/CQ/TCB memory, DMA addresses, doorbells, queue pointers, and phase/enabled state.
- `struct apple_nvmmu_tcb` mirrors command DMA permissions for hardware with LSQ/NVMMU.
- Platform lifecycle uses `apple_nvme_probe()`, `apple_nvme_remove()`, `apple_nvme_shutdown()`, suspend/resume PM ops, and `module_platform_driver()`.
- NVMe integration uses `nvme_ctrl_ops` and blk-mq ops `apple_nvme_mq_admin_ops`/`apple_nvme_mq_ops`.

## Control Flow
Probe allocates controller state, attaches power domains, maps MMIO resources, initializes SART/RTKit/reset, allocates queues and PRP pools, registers blk-mq tag sets, requests IRQ, initializes `nvme_ctrl`, adds the controller, allocates the admin queue, schedules reset, and asynchronously waits for scan. Reset work boots or wakes RTKit, waits for ANS boot status, configures hardware queue/NVMMU registers, enables the NVMe controller, initializes admin and IO queues, creates IO CQ/SQ, updates queue count, transitions the controller to live, and starts NVMe scanning. Request submission maps data into PRPs, writes SQ entries and TCBs, rings doorbells, and completion handling polls CQ entries, invalidates TCBs, finds requests by tag, unmaps DMA, and completes through NVMe core.

## Dependencies
The driver depends on blk-mq, NVMe core, DMA mapping and pools, interrupts, MMIO accessors, Apple RTKit, Apple SART, reset controls, power domains, OF platform matching, async probing, and cache/DMA ordering primitives.

## Integration Points
It registers as `nvme-apple` for Apple OF compatibles such as `apple,t8015-nvme-ans2` and `apple,t8103-nvme-ans2`. NVMe core sees it through `nvme_ctrl_ops`, queue operations, tag sets, scan/reset work, and namespace management.

## Risks
The controller has unusual shared tag-space and single-queue constraints; tag reservation and queue depth calculations must stay correct. Reset recovery cannot handle RTKit crashes without reboot. DMA mapping differs between old queue hardware and LSQ/NVMMU hardware. The local source snapshot includes duplicated function parameters and an extra brace near register-read helpers, which are build-breaking risks if not already patched elsewhere.

## Test/Build Signals
Signals include building `CONFIG_NVME_APPLE`, OF binding, RTKit boot logs, controller reset to live state, namespace scan, I/O with DMA/PRP mapping, IRQ and polling completions, suspend/resume, timeout-triggered reset, and removal/shutdown without outstanding blk-mq requests.
