# Research: sources/linux/lib/test_hmm.c

## Purpose
- Implements the HMM device-mirror test driver. It exposes simulated device memory through character devices so userspace can test HMM range faults, mirrored reads/writes, migration to and from device-private or device-coherent pages, exclusive mappings, snapshots, and dev_pagemap fault handling.

## Important APIs/Data Structures
- `struct dmirror` stores the opened mirror state, target device, XArray page table, mmu interval notifier, mutex, and flags.
- `struct dmirror_device` owns each character device, ZONE_DEVICE memory chunks, allocator free lists, and accounting.
- `struct dmirror_chunk` wraps a `dev_pagemap` range for simulated device memory.
- `dmirror_fops_unlocked_ioctl()` dispatches `HMM_DMIRROR_*` commands from `test_hmm_uapi.h`.
- `dmirror_devmem_ops` supplies `folio_free`, `migrate_to_ram`, and `folio_split` callbacks for dev_pagemap pages.

## Control Flow
- Module init allocates a character-device region, configures two private-memory devices and optionally two coherent-memory devices, allocates initial chunks, and registers `/dev/hmm_dmirror*` devices.
- Opening a device allocates per-file mirror state and registers an mmu interval notifier over the caller's address space.
- Read/write ioctls consult the mirror XArray, fault missing pages through `hmm_range_fault()`, and copy data through a vmalloc bounce buffer.
- Migration-to-device uses `migrate_vma_setup()`, allocates device pages, copies source data, migrates pages, and records writable mirror mappings.
- Migration-to-system and dev_pagemap faults allocate system pages, copy backing data, migrate pages back, and erase stale mirror entries.
- Release and module removal evict device chunks back to system memory, unmap dev_pagemap ranges, and free chunk metadata.

## Dependencies
- Depends on HMM, mmu interval notifiers, migrate_vma, dev_pagemap/memremap, character devices, xarrays, mmap locks, and page allocator APIs.
- Includes the local UAPI header `test_hmm_uapi.h` for ioctl numbers, command layout, flags, and protection codes.
- Optional coherent-device mode depends on module parameters `spm_addr_dev0` and `spm_addr_dev1` pointing at suitable special purpose memory.

## Integration Points
- Integrates with userspace HMM selftests through `/dev/hmm_dmirror0` and later devices.
- Uses the mm subsystem's migration and notifier APIs as a fake device driver would, providing regression coverage without real accelerator hardware.
- The snapshot ioctl returns protection bytes defined by the paired UAPI header for userspace verification.

## Risks
- The driver intentionally exercises delicate memory-management paths; bugs can corrupt process mappings or leak dev_pagemap pages.
- Device-private pages use `zone_device_data` for backing-page indirection, which differs from real hardware drivers and must be kept consistent during split/free/fault paths.
- Large folio fallback and split behavior are complex and can leave partial mappings if allocation failure paths regress.
- Coherent mode trusts module-supplied physical addresses and requires correct reserved memory sizing.

## Test/Build Signals
- Build signal is successful compilation with HMM and migration APIs available.
- Runtime signals include successful device creation, ioctl return 0, expected `cpages` and `faults`, correct copied data, expected snapshot protection bytes, and clean module unload.
- Failure signals include `-EINVAL`, `-EFAULT`, `-EBUSY`, `VM_FAULT_SIGBUS`, migration warnings, or leaked device-page accounting.
