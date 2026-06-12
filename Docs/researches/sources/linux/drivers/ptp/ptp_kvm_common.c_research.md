# Research: sources/linux/drivers/ptp/ptp_kvm_common.c

## Purpose

This file is the architecture-independent KVM virtual PTP clock driver. It registers a read-only PTP hardware clock in guests and routes time and cross-timestamp requests to architecture-specific KVM paravirtual clock hooks.

## Important APIs/Data Structures

- `struct kvm_ptp_clock` stores the registered `struct ptp_clock *` and a mutable copy of `struct ptp_clock_info`.
- `ptp_kvm_caps` defines a PTP clock named `KVM virtual PTP` with `gettime64` and `getcrosststamp` implemented, while adjustment, settime, and event enable operations return `-EOPNOTSUPP`.
- `kvm_ptp_lock` serializes calls into the architecture backend.
- `ptp_kvm_get_time_fn()` is the callback passed to `get_device_system_crosststamp()`.

## Control Flow

- Module init calls `kvm_arch_ptp_init()`. If the architecture backend reports unsupported, registration stops before creating a PTP device.
- On successful architecture init, the driver copies `ptp_kvm_caps` and registers a PTP clock with `ptp_clock_register()`.
- `ptp_kvm_gettime()` locks `kvm_ptp_lock`, calls `kvm_arch_ptp_get_clock()`, and returns the architecture-provided `timespec64`.
- `ptp_kvm_getcrosststamp()` calls `get_device_system_crosststamp()` with `ptp_kvm_get_time_fn()`. That callback disables preemption while obtaining the architecture cycle/time pair, then fills `system_counterval_t` and device time.
- Module exit unregisters the PTP clock and calls `kvm_arch_ptp_exit()`.

## Dependencies

- Architecture hooks declared in `linux/ptp_kvm.h` and implemented by files such as `ptp_kvm_x86.c` and `ptp_kvm_arm.c`.
- PTP core APIs from `linux/ptp_clock_kernel.h`.
- KVM paravirtual UAPI headers for hypercall and clock pairing definitions.
- Cross-timestamp infrastructure via `get_device_system_crosststamp()`.

## Integration Points

- Userspace sees this as a normal PHC character device, but only read and cross-timestamp operations are supported.
- Architecture backends provide wall-clock reads and cycle-correlated reads; the common code owns serialization and PTP registration.
- Time synchronization tools can use `getcrosststamp` for host/guest correlation when the architecture backend returns a compatible clocksource ID.

## Risks

- The spinlock is held across architecture calls, so backend latency or blocking behavior would be harmful.
- Error paths around preemption and locking must stay balanced; the callback drops the lock before re-enabling preemption on one failure path, which is delicate.
- The clock is intentionally non-adjustable; userspace expecting a steerable PHC must handle `-EOPNOTSUPP`.
- Registration failure after architecture initialization returns without calling `kvm_arch_ptp_exit()`, so backend changes should consider that unwind behavior.

## Test/Build Signals

- Build signal: one architecture backend must provide the `kvm_arch_ptp_*` hooks.
- Initialization signal: supported KVM guests should register a `KVM virtual PTP` clock; unsupported guests should return `-EOPNOTSUPP` without noisy errors.
- Runtime signal: `clock_gettime()` on the PHC should succeed, while adjtime/adjfine/settime should fail with unsupported-operation errors.
- Cross-timestamp signal: `PTP_SYS_OFFSET_PRECISE`-style userspace requests should exercise `get_device_system_crosststamp()`.
