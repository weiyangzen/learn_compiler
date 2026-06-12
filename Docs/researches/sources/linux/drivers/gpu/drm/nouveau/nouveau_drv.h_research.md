# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_drv.h

## Purpose
`nouveau_drv.h` is the central private driver header for the Nouveau DRM driver. It defines driver identity/version metadata, the per-open client object, the global `nouveau_drm` device state, logging helpers, PM/platform entry points, and legacy NVKM accessors used by older code paths.

## Important APIs/Data Structures
Key structures are `struct nouveau_cli`, which wraps per-file NVIF client/device/MMU/VMM state, ABI16 objects, schedulers, and deferred work; `struct nouveau_cli_work`, which associates client work with a `dma_fence`; and `struct nouveau_drm`, which holds NVKM/NVIF handles, TTM/GEM availability, fence state, channel/runlist metadata, display/hotplug state, hwmon/debugfs/LED/SVM/dmem hooks, and audio component state. Inline helpers include `nouveau_drm()`, `nouveau_cli()`, `nouveau_cli_vmm()`, `nouveau_cli_uvmm_locked()`, UVMM disabling helpers, `u_memcpya()`, and `nouveau_drm_use_coherent_gpu_mapping()`.

## Control Flow
Most content is declarative. Runtime flow comes from inline accessors selecting the active VMM: UVMM if initialized, SVM VMM if present, otherwise the normal client VMM. `u_memcpya()` bounds-checks user array byte size with overflow detection before copying. Logging macros route client-scoped and device-scoped diagnostics through DRM/device logging.

## Dependencies
The file depends on Linux notifier/mutex/workqueue primitives, DRM core/TTM/audio headers, Nouveau UAPI definitions, NVIF client/device/MMU/VMM/object/parent headers, and selected NVKM subdev headers for direct legacy access.

## Integration Points
Nearly every listed Nouveau file includes this header to obtain `nouveau_drm`, client state, logging, TTM/GEM fields, and subsystem pointers. Platform creation/removal prototypes connect this private state to Tegra platform probing.

## Risks
The header intentionally exposes direct NVKM accessors marked as discouraged for new code, which is risky for GSP-RM paths where NVKM modules may be stubbed. The VMM selection helpers encode ABI separation rules; mixing UVMM and legacy GEM paths can lead to wrong address-space assumptions.

## Test/Build Signals
Build coverage must include DRM_NOUVEAU with TTM, NVIF, and optional ACPI/audio/SVM users. Useful runtime signals are driver version reporting, correct client VMM selection, and absence of warnings from `u_memcpya()` overflow/error paths.
