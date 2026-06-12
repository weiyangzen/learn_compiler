# Research: sources/linux/drivers/virtio/virtio_rtc_arm.c

## Purpose
This file provides the Arm-specific hardware counter mapping used by virtio RTC PTP cross-timestamp support. It supplies a concrete `viortc_hw_xtstamp_params()` implementation for platforms where the virtio RTC device can cross timestamp against the Arm virtual counter.

## Important APIs/data structures
The single exported function is `viortc_hw_xtstamp_params(u8 *hw_counter, enum clocksource_ids *cs_id)`. It writes `VIRTIO_RTC_COUNTER_ARM_VCT` to the virtio RTC hardware-counter selector and `CSID_ARM_ARCH_COUNTER` to the kernel clocksource id.

## Control flow
The function has no branching: callers pass output pointers, the function assigns the Arm counter identifiers, and it returns zero. In builds without this architecture-specific implementation, `virtio_rtc_ptp.c` provides a weak fallback that returns `-EOPNOTSUPP`.

## Dependencies
The file includes `linux/clocksource_ids.h`, the UAPI virtio RTC definitions, and `virtio_rtc_internal.h`. It depends on the virtio RTC UAPI defining `VIRTIO_RTC_COUNTER_ARM_VCT` and the kernel clocksource layer defining `CSID_ARM_ARCH_COUNTER`.

## Integration points
`virtio_rtc_ptp.c` calls `viortc_hw_xtstamp_params()` before probing cross-timestamp capability and before doing `getcrosststamp`. The returned ids are sent to `viortc_cross_cap()` and `viortc_read_cross()` and are compared with `ktime_get_snapshot()`'s clocksource id.

## Risks
The function assumes the running system's active timekeeper source can match `CSID_ARM_ARCH_COUNTER`; `virtio_rtc_ptp.c` rejects cross timestamps if the current snapshot uses a different source. There is no pointer validation, so callers must supply valid output pointers.

## Test/build signals
Build coverage requires compiling virtio RTC PTP support on an Arm configuration that includes this file. Runtime signal is that PTP clock registration can advertise `getcrosststamp` when the virtio device reports cross capability for `VIRTIO_RTC_COUNTER_ARM_VCT` and `ktime_get_snapshot()` reports `CSID_ARM_ARCH_COUNTER`.
