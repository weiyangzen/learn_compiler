# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_migrate.h

## Purpose
This header exposes the KFD SVM migration interface when `CONFIG_HSA_AMD_SVM` is enabled. It declares migration direction constants and the public functions used to move SVM ranges between system memory and GPU VRAM.

## Important APIs/Data Structures
`enum MIGRATION_COPY_DIR` defines `FROM_RAM_TO_VRAM` and `FROM_VRAM_TO_RAM` for internal copy direction semantics. Public declarations are `svm_migrate_to_vram`, `svm_migrate_vram_to_ram`, and `svm_migrate_addr_to_pfn`. These functions operate on `struct svm_range`, `struct mm_struct`, `struct page`, AMDGPU devices, page-indexed start/last ranges, GPU node IDs, and migration trigger codes.

## Control Flow
The header has no executable control flow. It establishes that callers request migration of an inclusive page range to a best GPU location or back to RAM, optionally passing a CPU fault page for the page-fault migration path. The implementation handles VMA walking, HMM migration setup, SDMA copy, and state updates.

## Dependencies
The declarations are conditionally compiled under `IS_ENABLED(CONFIG_HSA_AMD_SVM)`. The header includes Linux locking/list/mm headers plus `kfd_priv.h` and `kfd_svm.h`, so it depends on KFD process/device and SVM range definitions.

## Integration Points
KFD SVM policy, prefetch, eviction, and fault-handling paths include this header to invoke migration. `svm_migrate_addr_to_pfn` is also part of the address conversion contract between amdgpu VRAM offsets and Linux zone-device PFNs.

## Risks
Callers must hold the locks described by the implementation comments: mmap read lock, SVM locks, and range migration mutex depending on direction. Passing ranges outside `prange` boundaries or a mismatched `mm_struct` causes faults or failed migration. Because declarations disappear when SVM is disabled, callers must also be protected by the same config condition or alternative stubs.

## Test/Build Signals
Build coverage should include both SVM-enabled and SVM-disabled configurations. Runtime validation comes from SVM migration tests that trigger RAM-to-VRAM, VRAM-to-RAM, and CPU page-fault migration paths with correct trigger propagation.
