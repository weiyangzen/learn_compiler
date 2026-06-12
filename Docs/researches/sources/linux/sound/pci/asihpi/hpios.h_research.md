# Research: sources/linux/sound/pci/asihpi/hpios.h

## Purpose

`hpios.h` defines the Linux-kernel OS adaptation layer for the AudioScience HPI driver. It selects kernel-mode HPI build macros, provides DMA-memory and ioctl data structures, maps HPI debug severities to kernel log levels, and defines locking wrappers used by the HPI message and adapter layers.

## Important APIs and Data Structures

Key structures are `struct consistent_dma_area`, `struct hpi_ioctl_linux`, `struct hpios_spinlock`, and `struct hpi_adapter`. Inline helpers expose DMA physical and virtual addresses and validity checks. Locking macros include `hpios_msgxlock_*`, `hpios_dsplock_*`, and `hpios_alistlock_*`. `HPI_IOCTL_LINUX` defines the user ioctl command.

## Control Flow

Inline DMA helpers simply copy stored addresses or test `size`. `cond_lock()` chooses `spin_lock()` when IRQs are disabled and `spin_lock_bh()` otherwise, recording the context so `cond_unlock()` can use the matching unlock operation. The locking macros route message, DSP, and adapter-list locks through those helpers or direct spinlocks.

## Dependencies

The header includes Linux IO, ioctl, kernel, string, device, firmware, interrupt, PCI, mutex, and spinlock headers. It also depends on HPI constants and structures supplied by surrounding ASI HPI headers.

## Integration Points

`hpioctl.c` uses `struct hpi_adapter` and `struct hpi_ioctl_linux`. `hpimsgx.c` uses message-lock macros. Hardware HPI code uses DMA-area helpers and DSP lock macros. User-space ABI code depends on `HPI_IOCTL_LINUX`.

## Risks

`hpios_spinlock.lock_context` is stored in the lock object, so mixed nested contexts on the same lock would be unsafe. DMA physical address access returns a `u32`, which is only appropriate for hardware paths constrained to 32-bit DMA. The ioctl command uses a shared letter namespace noted as potentially conflicting in comments.

## Test and Build Signals

Build signals include successful compilation under Linux kernel configuration variants and debug builds. Runtime signals include no lockdep complaints in ALSA atomic and non-atomic call paths, correct ioctl structure marshalling, and coherent DMA areas reporting valid addresses only after allocation.
