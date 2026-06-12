# Research: sources/linux/drivers/net/wireless/ath/wil6210/wil_platform.h

## Purpose

`wil_platform.h` defines the platform abstraction between the wil6210 core driver and board/platform-specific support code. It enumerates platform events, features, and capabilities, declares driver-to-platform operations, declares platform-to-driver recovery callbacks, and exposes platform module init/exit and initialization functions.

## Important APIs and Data Structures

- `enum wil_platform_event` lists notifications from the core driver: firmware crash, pre-reset, firmware ready, pre-suspend, and post-suspend.
- `enum wil_platform_features` lists features the core can request or advertise, including external firmware clock control and triple MSI.
- `enum wil_platform_capa` lists platform capabilities consumed by the driver, including radio-on suspend support, T power-on 0, and external clock.
- `struct wil_platform_ops` is filled by platform support and called by the wil driver for bus bandwidth requests, suspend/resume, uninit, event notification, capability query, and feature setting.
- `struct wil_platform_rops` is filled by the wil driver and called back by platform support for ramdump storage and firmware recovery.
- `wil_platform_init()`, `wil_platform_modinit()`, and `wil_platform_modexit()` define the lifecycle API.

## Control Flow

The core driver prepares a `struct wil_platform_ops` instance and optional recovery callbacks, then calls `wil_platform_init()`. A real platform layer would fill operation callbacks, copy `rops` if it supports crash recovery, and return an opaque handle. Later, the driver uses that handle with callbacks for bus scaling, power transitions, event notification, and capability negotiation. On teardown, platform uninitialization can be called through `ops->uninit()` and module exit through `wil_platform_modexit()`.

## Dependencies

The header forward-declares `struct device` and otherwise depends on common integer/bool types being available through including context. `wil6210.h` includes this header to size `platform_capa` and embed `struct wil_platform_ops` in `struct wil6210_priv`; `wil_platform.c` implements the declared functions.

## Integration Points

- Firmware recovery can notify `WIL_PLATFORM_EVT_FW_CRASH` and use `wil_platform_rops.ramdump`/`fw_recovery` when a platform wants coordinated crash handling.
- Power management uses suspend/resume operations and capabilities such as `WIL_PLATFORM_CAPA_RADIO_ON_IN_SUSPEND`.
- Bus performance scaling can call `bus_request()` with KBytes/sec values defined in `wil6210.h`.
- Feature negotiation can call `set_features()` with bits from `enum wil_platform_features`.

## Risks

- The callback table is optional by convention, so call sites must check function pointers before use unless a real platform implementation guarantees them.
- Capability and feature enum values are used as bit positions; adding or reordering values can break stored bitmaps.
- The lifetime of `rops` is documented as copied by the platform driver, so implementations must not retain a pointer to stack storage.
- `uint32_t` and `bool` are used in the header without local includes; it relies on kernel include context to provide them.

## Test and Build Signals

- Build should cover both the default stub implementation and any platform-specific replacement.
- API tests should verify callback tables are filled or left NULL consistently with capability bits.
- Power-management integration should verify pre/post suspend notifications and radio-on suspend capability behavior.
- Crash-recovery integration should verify ramdump and firmware-recovery callbacks are copied and invoked with the original `wil_handle`.
