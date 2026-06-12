# Research: sources/linux/drivers/gpu/drm/panthor/panthor_device.h

## Purpose
Defines core Panthor device and file state plus shared helper APIs, exception codes, IRQ-handler generation, and MMIO register accessors used across the driver.

## Important APIs and Data Structures
`struct panthor_device` embeds `drm_device` and stores SoC data, MMIO base, clocks, coherency, queried GPU/CSIF info, subsystem pointers, unplug/reset/PM state, profiling mask, max frequency, and optional debugfs GEM list. `struct panthor_file` stores per-open VM and group pools, user MMIO offset, and accounting stats. `struct panthor_irq` stores IRQ number, mask, mask lock, and state. Enums cover PM state, IRQ state, profiling flags, and DRM exception codes. The `PANTHOR_IRQ_HANDLER()` macro generates raw/threaded IRQ handlers plus suspend/resume/event-mask helpers. Inline helpers wrap reset scheduling, runtime resume-and-get recovery, MMIO reads/writes, 64-bit register access, counter-safe reads, and polling.

## Control Flow
The generated IRQ flow checks `*_INT_STAT`, atomically transitions ACTIVE to PROCESSING, masks interrupts, processes raw status in the threaded handler until drained, then restores masks if still active. Suspend/resume helpers force masks off/on around IRQ synchronization. Reset scheduling atomically marks a reset pending and queues reset work only while PM state is active. Runtime resume wrapper recovers from failed runtime PM resumes by forcing a suspended state once.

## Dependencies
Depends on Linux atomic, spinlock, PM runtime, regulator, io-pgtable, DRM device/MM/GPU scheduler, and Panthor UAPI headers. MMIO helpers depend on `ptdev->iomem`. IRQ macros assume register prefixes expose `_INT_STAT`, `_INT_RAWSTAT`, `_INT_MASK`, and `_INT_CLEAR`.

## Integration Points
Included by nearly all Panthor modules. The device/file structs are the primary shared state contract. The IRQ macro is used by GPU and firmware job IRQ implementations. Exception codes are used for fault naming and determining whether an exception is a fault.

## Risks
The IRQ macro encodes subtle race handling; consumers must update masks under `mask_lock` and use generated suspend/resume helpers during PM. The `user_mmio.offset` comment warns that userspace can change the raw offset, so only adjusted offsets should guide kernel mapping decisions after `panthor_mmap()`. Direct MMIO helpers assume runtime PM and unplug protection are handled by callers.

## Test and Build Signals
Build signal is broad because this header is included by all Panthor modules. Runtime signals include stable IRQ masking across suspend/resume, reset work scheduling only in active PM state, correct exception names in fault logs, and valid fd-private state allocation on open.
