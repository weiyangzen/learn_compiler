# Research: sources/linux/drivers/ptp/ptp_chardev.c

## Purpose
`ptp_chardev.c` implements the user-facing character-device operations for PTP clocks: open/release, ioctl handling, pin multiplexing, event masking, polling, and reading external timestamp events.

## Important APIs/Data Structures
- `struct timestamp_event_queue` instances are allocated per open file and linked into `ptp->tsevqs`; each has a ring buffer, spinlock, channel mask bitmap, and debugfs state.
- `ptp_disable_all_events()` and `ptp_set_pinfunc()` manage driver event sources and pin function/channel assignments.
- `ptp_ioctl()` dispatches UAPI commands including capability queries, EXTTS/PEROUT/PPS control, system offset sampling, pin get/set, event masks, and cycle-based offset sampling.
- `ptp_poll()` and `ptp_read()` expose queued external timestamp events to userspace.

## Control Flow
`ptp_open()` allocates a per-file queue, enables all event channels in its mask, links the queue under `tsevqs_lock`, stores it in `pccontext->private_clkdata`, and creates debugfs mask visibility. `ptp_release()` removes the debugfs entry, unlinks the queue, and frees it. Ioctl paths copy UAPI structures from userspace, validate reserved fields/indices/flags, use `pincfg_mux` for pin/event configuration, call driver `enable()` callbacks, and copy results back. `ptp_read()` waits for queue data or defunct state, then drains events under queue lock into userspace-sized chunks.

## Dependencies
The file depends on `ptp_private.h`, POSIX clock plumbing, Linux PTP UAPI structs/constants, user-copy helpers, debugfs, capability checks, wait queues, bitmaps, and driver-provided `struct ptp_clock_info` methods such as `enable`, `verify`, `gettime64`, `gettimex64`, `getcrosststamp`, and cycle timestamp callbacks.

## Integration Points
`ptp_clock.c` installs these operations in `ptp_clock_ops`, allocates the default event queue, and calls `ptp_disable_all_events()` during unregister. Hardware drivers receive validated `ptp_clock_request` objects through their `enable()` methods. Userspace tools such as `phc2sys`, `testptp`, and PTP daemons interact through these ioctls and reads.

## Risks
UAPI compatibility is sensitive: v1/v2 ioctl reserved fields and flags are validated differently. Event masks are per-open queue and can drop old events when the ring fills. Pin mux changes disable previous assignments and depend on driver `verify()` correctness. PPS enabling requires `CAP_SYS_TIME`; missing permission handling is user-visible.

## Test/Build Signals
Signals include successful `PTP_CLOCK_GETCAPS`, valid rejection of bad indices/flags/reserved fields, readable EXTTS events after driver `ptp_clock_event()`, poll wakeups, per-open mask behavior, and clean release without leaked debugfs queue directories.
