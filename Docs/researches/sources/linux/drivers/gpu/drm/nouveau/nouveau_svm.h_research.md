# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_svm.h

## Purpose
`nouveau_svm.h` declares Nouveau shared virtual memory support and provides no-op stubs when SVM is disabled.

## Important APIs/Data Structures
`struct nouveau_svmm` stores an `mmu_notifier`, the SVM-capable `nouveau_vmm`, an unmanaged VA range, and a mutex. Real APIs include device SVM init/fini/suspend/resume, per-client SVMM init/fini, channel instance join/part, SVM bind/migration ioctl handling, GPU invalidation, and PFN allocation/map helpers.

## Control Flow
When `CONFIG_DRM_NOUVEAU_SVM` is enabled, callers can initialize global fault-buffer handling, create an SVM VMM for a client, attach channel instance pointers, invalidate ranges on CPU MMU notifier events, and map PFN arrays into the GPU VMM. When disabled, init/fini/suspend/resume are no-ops and user-facing init/bind calls return `-ENOSYS`.

## Dependencies
It depends on NVIF OS types, Linux MMU notifier infrastructure, DRM file/device types, Nouveau VMM, and optional HMM/device-private-memory implementation code.

## Integration Points
The header connects the core client lifecycle, channel lifecycle, SVM ioctls, dmem migration, and GPU fault replay path.

## Risks
Conditional stubs must match real behavior closely enough for callers to compile and fail gracefully. `nouveau_svmm` is tied to a process `mm`, so lifetime through MMU notifier release is central.

## Test/Build Signals
Build with `CONFIG_DRM_NOUVEAU_SVM=y` and disabled should succeed. Runtime signals include `-ENOSYS` when disabled and successful SVM init/bind/fault handling when enabled on supported Pascal-or-older hardware.
