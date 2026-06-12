# Research: sources/linux/drivers/video/fbdev/pxa3xx-gcu.c

## Purpose
`pxa3xx-gcu.c` is a misc-device driver for the PXA3xx Graphics Controller Unit. It provides a userspace command-submission path using DMA-coherent shared memory, batch buffers submitted by `write()`, ioctls for reset and idle wait, mmap of shared state/MMIO, and interrupt-driven batch completion.

## Important APIs/Data Structures
- `struct pxa3xx_gcu_batch` describes one DMA-coherent command batch buffer: list link, CPU pointer, DMA address, and length.
- `struct pxa3xx_gcu_priv` holds device/MMIO/clock state, shared DMA area, misc device, wait queues, spinlock, timestamp base, and free/ready/running batch lists.
- `struct pxa3xx_gcu_shared` is defined in `pxa3xx-gcu.h` and is mapped to userspace for ring buffer, state flags, stats, physical buffer address, and ABI magic.
- Register macros define GCU control, interrupt status/enable, and ring-buffer base/length/head/tail/execution-head registers.
- `pxa3xx_gcu_miscdev_fops` exposes `.open`, `.write`, `.unlocked_ioctl`, and `.mmap`.

## Control Flow
- `pxa3xx_gcu_probe()` allocates private state, initializes wait queues/spinlock, configures the misc device, maps MMIO, gets/enables the clock, requests IRQ, allocates shared DMA memory, registers the misc device, allocates eight DMA batch buffers, stores drvdata, resets hardware, and optionally starts debug timer support.
- `pxa3xx_gcu_reset()` disables interrupts, aborts hardware, clears shared memory, initializes shared metadata/magic, sets ring base/tail/length, and enables all interrupts except EOB.
- `pxa3xx_gcu_write()` counts 32-bit words, rejects batches that fill the reserved end-command slot, waits for a free buffer if needed, copies userspace commands, appends a batch-buffer-end command, queues the buffer, and starts hardware with `run_ready()` when idle.
- `run_ready()` writes an indirect batch list into the shared ring buffer, moves ready batches to running, sets `hw_running`, and programs ring base, tail, and length.
- `pxa3xx_gcu_handle_irq()` handles end-of-extended-batch interrupts: flushes running batches back to free, wakes free waiters, either starts the next ready list or marks hardware idle and wakes idle waiters, updates stats, clears interrupt status, and returns handled.
- `pxa3xx_gcu_wait_idle()` and `pxa3xx_gcu_wait_free()` use interruptible timeouts and progress checks to avoid indefinite stalls.
- `pxa3xx_gcu_remove()` waits idle, deregisters misc device, frees shared DMA memory, disables clock, and frees batch buffers.

## Dependencies
- Linux platform driver, miscdevice, DMA coherent allocation/mmap, wait queues, spinlocks, IRQs, clocks, user-copy, MMIO, and optional OF matching.
- Header `"pxa3xx-gcu.h"` supplies ABI structures, batch sizing, magic, and ioctl numbers.
- Requires a fixed misc minor `PXA3XX_GCU_MINOR` from kernel miscdevice definitions.

## Integration Points
- Registers platform driver `pxa3xx-gcu` with OF compatible `marvell,pxa300-gcu`.
- Exposes `/dev/pxa3xx-gcu` through `misc_register()`.
- Userspace can mmap offset `0` for shared DMA state and offset `SHARED_SIZE >> PAGE_SHIFT` for noncached MMIO.
- Intended userspace counterpart is DirectFB or similar code that serializes access and writes GCU commands.

## Risks
- Userspace is trusted to provide valid GCU command streams and synchronization; comments explicitly rely on userspace locking for some stats/state.
- MMIO mmap grants direct register access to userspace, increasing ABI and safety exposure.
- `copy_from_user()` partial-copy return is treated as generic `-EFAULT`, but batch state must be carefully restored.
- Running and ready list handling is spinlock-protected, but shared flags are also read outside locks in wait paths.
- Removal waits for idle but does not force-abort hardware if idle wait times out.
- Bootloader/system-bus arbiter dependency is documented as a warning and may cause hardware failure outside Linux control.

## Test/Build Signals
- Build should verify misc minor availability, DMA APIs, OF guards, and the shared ABI header.
- Probe tests should cover missing MMIO/IRQ/clock, misc registration failure, shared DMA allocation failure, and batch-buffer allocation failure.
- Runtime tests include mmap size/offset validation, reset ioctl, wait-idle ioctl, successful write submission, interrupt completion, timeout paths, and stats increments in shared memory.
