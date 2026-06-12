# Research: sources/linux/drivers/virtio/virtio_rtc_internal.h

## Purpose
This header defines the internal interfaces shared by the virtio RTC core, RTC class adapter, PTP adapter, and architecture-specific cross-timestamp helpers. It keeps subsystem-facing code independent from the private `struct viortc_dev` layout.

## Important APIs/data structures
The header forward-declares `struct viortc_dev`, `struct viortc_class`, and `struct viortc_ptp_clock`. Core request APIs include `viortc_read()`, `viortc_read_cross()`, `viortc_cross_cap()`, alarm read/set helpers, and `viortc_class_from_dev()`. PTP APIs are `viortc_ptp_register()` and `viortc_ptp_unregister()`, with inline stubs when `CONFIG_VIRTIO_RTC_PTP` is disabled. The hardware counter hook is `viortc_hw_xtstamp_params()`. RTC class APIs are `viortc_class_alarm()`, `viortc_class_stop()`, `viortc_class_register()`, and `viortc_class_init()`, with inline stubs when `CONFIG_VIRTIO_RTC_CLASS` is disabled.

## Control flow
The header itself has no runtime flow. Compile-time conditionals decide whether callers link against real PTP/RTC-class implementations or local stubs. Stubs return `NULL`, `ERR_PTR(-ENODEV)`, or `-ENODEV` as appropriate, allowing the core driver to keep one call pattern across configurations.

## Dependencies
It includes device, error-pointer, PTP clock, and basic type headers. It relies on config symbols `CONFIG_VIRTIO_RTC_PTP` and `CONFIG_VIRTIO_RTC_CLASS` to select real declarations versus stubs.

## Integration points
`virtio_rtc_driver.c`, `virtio_rtc_class.c`, `virtio_rtc_ptp.c`, and `virtio_rtc_arm.c` include this header. The header is the contract boundary between core virtio message transport and the Linux RTC/PTP class integrations.

## Risks
The stub return values are part of control-flow semantics: `viortc_ptp_register()` returning `NULL` means "not available" rather than failure, while `viortc_class_init()` returning `ERR_PTR(-ENODEV)` is an error-style result. Callers must distinguish `NULL` from `ERR_PTR()`. `viortc_hw_xtstamp_params()` has no config stub in this header; the weak fallback is implemented in the PTP file.

## Test/build signals
Compile matrix coverage should include PTP enabled/disabled and RTC class enabled/disabled. Correct behavior is that the core driver builds in all combinations and gracefully skips unavailable class integrations without unresolved symbols.
