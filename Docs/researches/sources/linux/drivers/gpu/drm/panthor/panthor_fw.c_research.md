# Research: sources/linux/drivers/gpu/drm/panthor/panthor_fw.c

## Purpose
Loads, maps, starts, stops, resets, and communicates with the Mali CSF firmware MCU. It parses firmware binaries, creates MCU VM sections, initializes shared host/FW interfaces, handles job IRQs, waits for req/ack completion, rings doorbells, and runs a firmware watchdog.

## Important APIs and Data Structures
Private structures include firmware binary headers/entries, iterators, `panthor_fw_section`, `panthor_fw_iface`, and `struct panthor_fw`. Public APIs expose interface getters, endpoint request helpers, queue/suspend buffer allocation, firmware VM access, pre/post reset, init/unplug, global/CSG ack waits, and CSG doorbell ringing. Constants define firmware path `mali_csffw.bin`, shared MCU region, minimum CSG/CS counts, timeout values, and interface version helpers.

## Control Flow
Init allocates firmware state, requests the job IRQ, powers L2, creates the MCU VM, loads the architecture-specific firmware path, maps each firmware section into the MCU VM, activates the VM, starts the MCU, validates and initializes global/CSG/CS interfaces from the shared section, and configures global timers/counters/interrupt masks. Firmware loading validates the binary header, iterates entries, handles interface sections and build-info metadata, allocates kernel BOs at required MCU VAs, initializes data/zeroed memory, and DMA-syncs to device. Reset prework cancels watchdog, optionally asks the MCU to halt for a fast reset, suspends IRQ, and disables MCU. Post reset reactivates the VM, reloads sections on slow reset or marks MCU active on fast reset, restarts firmware, and reinitializes the global interface. Job IRQs clear status, mark booted on global interface interrupt, wake ack waiters, then report firmware events to the scheduler.

## Dependencies
Depends on Linux firmware loading, DMA sync, polling, delayed work, platform IRQs, DRM managed allocation/logging, Panthor device/GEM/GPU/HW/MMU/scheduler/register APIs, and tracepoints. Firmware memory allocation uses `panthor_kernel_bo_create()` and the MCU VM from Panthor MMU code.

## Integration Points
Called from `panthor_device_init()`, reset work, suspend/resume, and unplug. Scheduler code consumes global/CSG/CS interface pointers, ack waits, queue interface allocation, suspend buffer allocation, and doorbell helpers. GPU/HW code provides L2 power control. The module advertises supported firmware blobs through `MODULE_FIRMWARE()`.

## Risks
Firmware binary validation is security-critical because it maps sections at firmware-provided VAs and parses interface offsets. Shared interface pointers must stay within the shared section. Req/ack waits combine short atomic polling and sleeping waits; missed IRQ wakeups or stale masks can cause timeouts and resets. Fast reset assumes a clean MCU halt; failed halt forces slow reload. Unsupported protected sections are ignored, so firmware requiring protected mode would not work.

## Test and Build Signals
Build requires firmware, DMA, DRM, and Panthor subsystem symbols. Runtime signals include successful request of `arm/mali/archX.Y/mali_csffw.bin`, boot interrupt within one second, interface version log, watchdog pings without timeout, successful group/stream interface validation, and clean reset/suspend/resume cycles.
