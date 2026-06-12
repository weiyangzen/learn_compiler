# Research: sources/linux/drivers/virtio/virtio_rtc_ptp.c

## Purpose
This file exposes virtio RTC clocks as Linux PTP hardware clocks. It supports read-only PHC time reads and, when platform and device capabilities align, cross timestamps between the virtio RTC clock and a hardware counter.

## Important APIs/data structures
`struct viortc_ptp_clock` stores the registered `ptp_clock`, backing `viortc_dev`, `ptp_clock_info`, virtio clock id, and a `have_cross` flag. `struct viortc_ptp_cross_ctx` carries a device time and `system_counterval_t` into `get_device_system_crosststamp()`. The PTP operations table template implements `.gettimex64`, `.getcrosststamp`, and unsupported adjustment/set/enable operations. Public internal APIs are `viortc_ptp_register()` and `viortc_ptp_unregister()`.

## Control flow
Registration allocates a PTP wrapper, copies the operations template, assigns a name, probes cross-timestamp support with `viortc_ptp_get_cross_cap()`, removes `.getcrosststamp` if unsupported, and calls `ptp_clock_register()`. Cross-cap probing first asks `viortc_hw_xtstamp_params()` for a platform counter; if unsupported, cross timestamps are simply disabled. If a counter exists, it asks the virtio device via `viortc_cross_cap()`.

`gettimex64` brackets `viortc_read()` with PTP system pre/post timestamps and converts nanoseconds to `timespec64`, rejecting values above `S64_MAX`. `getcrosststamp` verifies cross support, re-fetches platform counter parameters, checks that the active timekeeper clocksource matches the expected id, reads the cross timestamp with `viortc_read_cross()`, and passes the pre-collected result through `get_device_system_crosststamp()`.

## Dependencies
The file depends on PTP clock APIs, `get_device_system_crosststamp()`, `ktime_get_snapshot()`, clocksource ids, virtio RTC UAPI types, and the core virtio RTC request helpers. It provides a weak `viortc_hw_xtstamp_params()` fallback that returns `-EOPNOTSUPP` unless an architecture file overrides it.

## Integration points
`virtio_rtc_driver.c` calls `viortc_ptp_register()` for each discovered clock when PTP support is enabled and later calls `viortc_ptp_unregister()` during cleanup. `virtio_rtc_arm.c` supplies the Arm-specific hardware counter mapping used by cross timestamps.

## Risks
This is intentionally read-only: adjust, settime, and enable all return `-EOPNOTSUPP`. Cross timestamps can fail if the host supports the counter but the guest timekeeper is currently using a different clocksource. Device reads can take milliseconds, so the code obtains the device/hardware counter pair before invoking the crosststamp helper. Nanosecond values beyond kernel time limits are rejected.

## Test/build signals
Build with `CONFIG_VIRTIO_RTC_PTP`. Runtime signals include PHC registration with the expected name, successful `gettimex64`, `.getcrosststamp` present only when platform and device capability checks pass, and clean unregister on device removal.
