# Research: sources/linux/drivers/gpu/drm/lima/lima_device.h

## Purpose
This header defines Lima's central device, IP-block, and pipe identifiers/state. It is the shared contract between the platform driver, hardware IP modules, scheduler integration, VM setup, devfreq, and error-dump support.

## Important APIs/Data Structures
`enum lima_gpu_id` distinguishes Mali-400 and Mali-450. `enum lima_ip_id` enumerates PMU, GP/PP MMUs, GP/PP processors, L2 caches, DLBU, bcast, and broadcast PP/MMU IPs. `struct lima_ip` stores per-IP device pointer, id, presence, MMIO, IRQ, and a union used as async reset flag, L2 lock, or mask. `enum lima_pipe_id` names GP and PP scheduler pipes. `struct lima_device` stores Linux/DRM devices, GPU versions, clocks/reset/regulator, all IPs, scheduler pipes, VM range, DLBU backing page, devfreq state, and error-dump state. Public helpers include `to_lima_dev`, `lima_device_init`, `lima_device_fini`, `lima_ip_name`, `lima_poll_timeout`, and suspend/resume prototypes.

## Control Flow
The header has no standalone runtime flow. `lima_device.c` fills `struct lima_device`, initializes `struct lima_ip` entries, attaches IPs to scheduler pipes, and uses `lima_poll_timeout` for short hardware waits. Other modules use the enums to index IP and pipe arrays consistently.

## Dependencies
It includes DRM device definitions, Linux delay/list/mutex helpers, and local scheduler, dump, and devfreq headers.

## Integration Points
Every listed Lima C file uses this header either directly or through a local module header. The platform driver stores `struct lima_device` as DRM private data, hardware modules use `struct lima_ip`, and GEM/submit paths target `struct lima_sched_pipe` entries inside the device.

## Risks
The `lima_ip.data` union is reused for unrelated meanings, so each IP type must only access its intended member. Enum ordering is ABI-like inside the driver because arrays and register-offset descriptor tables depend on it. `lima_poll_timeout` returns success based on a callback becoming true, so callback semantics must be precise.

## Test/Build Signals
Build validates all module references to the shared types. Runtime signals include correct GPU id detection, IP presence flags, scheduler pipe setup, poll timeout behavior, devfreq state embedding, and error-dump list initialization.
