# Research: sources/linux/drivers/macintosh/via-cuda.c

## Purpose
`via-cuda.c` drives Cuda and Egret system controllers connected through a 6522 VIA. These controllers provide ADB, RTC, NVRAM/power functions, and unsolicited controller packets on older PowerMac and 68k Macintosh systems.

## Important APIs/Data Structures
- `via_cuda_driver` is the unified ADB driver when `CONFIG_ADB` is enabled.
- `cuda_state` tracks `idle`, send, read, and reply phases.
- `current_req`/`last_req` queue `struct adb_request` objects.
- `cuda_request()` and `cuda_poll()` are exported controller APIs.
- `cuda_get_time()` and `cuda_set_rtc_time()` convert between Mac epoch and Unix epoch.

## Control Flow
`find_via_cuda()` locates the VIA hardware by machine config or OF node, maps registers, initializes signal direction/shift-register mode, synchronizes with Cuda/Egret, and enables autopoll. `via_cuda_start()` maps/requests the IRQ and marks the controller fully initialized. Requests are validated, queued, and started if the state machine is idle. The interrupt handler advances the VIA handshake state, handles collisions with unsolicited input, reads replies into the request or local buffer, completes requests outside the spinlock, and dispatches input packets to ADB or logs unknown packets.

## Dependencies
The file depends on ADB, Cuda command definitions, OF address/IRQ parsing on PPC, classic Macintosh VIA data on m68k, PowerMac feature/controller globals, and low-level MMIO helpers.

## Integration Points
It registers as an ADB transport, exports Cuda request/poll APIs for other kernel code, and supplies RTC accessors. `adb_input()` receives ADB packets, and `sys_ctrler` is set to `SYS_CTRLER_CUDA` on PPC.

## Risks
The protocol is timing-sensitive, especially Egret's inverted/delayed handshake. Reply buffers are fixed and overflow is clipped by discarding bytes. Several synchronous operations busy-poll until completion. Power/RTC callers depend on controller responsiveness without broad timeout handling after initialization.

## Test/Build Signals
Build requires platform-specific VIA definitions. Runtime signals include `Macintosh Cuda and Egret driver.`, successful ADB keyboard/mouse autopoll, correct RTC get/set behavior, and absence of timeout messages from `cuda_init_via()`.
