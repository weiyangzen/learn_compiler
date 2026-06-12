# Research: sources/linux/drivers/ptp/ptp_private.h

## Purpose

This header contains private declarations shared by the Linux PTP core implementation files in this directory. It defines the internal PTP clock object, timestamp event queues, virtual clock state, constants, helpers, and cross-file prototypes for chardev, sysfs, pin, and vclock support.

## Important APIs/Data Structures

- `struct timestamp_event_queue` is the per-open/per-reader external timestamp FIFO, including the fixed event buffer, head/tail indices, spinlock, list linkage, mask, and debugfs state.
- `struct ptp_clock` wraps the POSIX clock, device, driver `ptp_clock_info`, device number, PPS source, event queues, pin sysfs data, auxiliary worker, virtual-clock tracking, free-run metadata, and debugfs root.
- `struct ptp_vclock` stores the relationship between a physical PTP clock and a registered virtual clock, including its own clock info, cyclecounter, timecounter, hash node, and mutex.
- Constants define timestamp FIFO sizing, default/max virtual clocks, max channels, and lockdep subclasses for physical vs virtual clocks.
- Inline helpers include `queue_cnt()`, `ptp_vclock_in_use()`, and `ptp_clock_freerun()`.
- Prototypes expose private routines implemented in `ptp_chardev.c`, `ptp_sysfs.c`, and `ptp_vclock.c`.

## Control Flow

- Core registration code allocates/fills `struct ptp_clock`, then chardev, sysfs, debugfs, PPS, and auxiliary worker paths share this internal object.
- External timestamp readers use `timestamp_event_queue`; `queue_cnt()` reads head/tail with `READ_ONCE()` and pairs with writers that update `tail` via `WRITE_ONCE()`.
- Virtual clock sysfs code uses `ptp_vclock_register()`/`ptp_vclock_unregister()` and records child clock indices in `ptp_clock::vclock_index`.
- `ptp_clock_freerun()` tells physical clock code whether it must avoid disruptive hardware adjustments while virtual clocks exist and the parent lacks raw cycle support.

## Dependencies

- Kernel device, cdev, POSIX clock, kthread worker, mutex, spinlock, list, bitmap, debugfs, and PTP/PPS headers.
- Shared implementation files in the same directory provide the declared functions.
- `ptp_clock_info` callbacks from drivers determine which sysfs attributes and virtual-clock behaviors are available.

## Integration Points

- This header is the internal contract between PTP core source files, not a public driver API.
- Sysfs uses `ptp_groups`, pin group population, and virtual-clock functions declared here.
- Chardev open/read/poll/ioctl/release paths use the `ptp_clock` and timestamp queue structures.
- Virtual clocks rely on the physical clock fields `max_vclocks`, `n_vclocks`, `has_cycles`, and `is_virtual_clock`.

## Risks

- `queue_cnt()` is intentionally lockless for readers; changes to queue head/tail update ordering must preserve the documented `READ_ONCE()`/`WRITE_ONCE()` pairing.
- `ptp_vclock_in_use()` returns true if mutex acquisition is interrupted, conservatively treating the physical clock as busy.
- Virtual clocks cannot stack on virtual clocks; removing that guard would create locking and semantic problems.
- The internal structure layout is shared across multiple files, so adding fields may require initialization and teardown updates elsewhere.

## Test/Build Signals

- Build signal: all PTP core C files should compile against these declarations without public header leakage.
- Sysfs signal: pin groups and virtual-clock attributes depend on the fields and prototypes declared here.
- Chardev signal: external timestamp reads and polling rely on timestamp queue count correctness.
- Virtual-clock signal: creating/removing virtual clocks should update `n_vclocks` and preserve physical-clock free-run decisions.
