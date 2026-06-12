# Research: sources/linux/drivers/ptp/ptp_vclock.c

## Purpose

This file implements PTP virtual clocks layered on top of physical PTP clocks. A virtual clock has its own adjustable timecounter state while deriving raw cycles or timestamps from a parent physical PHC.

## Important APIs/Data Structures

- `struct ptp_vclock` is defined in `ptp_private.h` and contains the parent clock, registered child clock, PTP info, cyclecounter, timecounter, mutex, and RCU hash node.
- `vclock_hash` maps virtual PTP clock indices to `ptp_vclock` objects for timestamp conversion.
- `ptp_vclock_info` provides common virtual clock callbacks for adjustment, settime, and periodic refresh.
- `ptp_vclock_register()` and `ptp_vclock_unregister()` create and destroy virtual clocks.
- Built-in builds export `ptp_get_vclocks_index()` and `ptp_convert_timestamp()`.

## Control Flow

- Registration allocates a virtual clock, copies the base info, selects either `gettimex64` or `gettime64` behavior depending on parent cycle support, optionally wires cross-timestamp conversion, registers the child PTP clock, initializes the timecounter, schedules refresh work, and inserts the clock into the RCU hash.
- The virtual cyclecounter read callback calls the parent `getcycles64()` and converts the returned timespec to nanoseconds.
- `adjfine()` updates the virtual cyclecounter multiplier after reading the timecounter; `adjtime()` offsets the timecounter; `settime()` reinitializes it.
- `gettimex64()` asks the parent for cycles plus system timestamps, then maps parent cycles through the virtual timecounter.
- `getcrosststamp()` asks the parent for cross cycles and replaces the device timestamp with the virtualized timecounter value.
- Unregistration removes the hash entry with RCU synchronization, unregisters the child PHC, and frees memory.

## Dependencies

- PTP internal structures from `ptp_private.h`.
- Generic timecounter/cyclecounter APIs through included PTP/time headers.
- Hashtable, RCU, mutex, and allocation helpers.
- Parent physical clock callbacks such as `getcycles64`, `getcyclesx64`, and `getcrosscycles`.

## Integration Points

- `ptp_sysfs.c` creates and removes virtual clocks via the physical clock's `n_vclocks` attribute.
- `ptp_get_vclocks_index()` lets built-in consumers discover child virtual clock indices for a physical PTP index.
- `ptp_convert_timestamp()` maps a hardware timestamp from parent time into a virtual clock's time domain.
- Lockdep subclassing marks virtual clock POSIX clock locks separately from physical clock locks.

## Risks

- Virtual clocks cannot be stacked; callers must avoid registering one on a virtual parent.
- Parent clocks without cycle callbacks fall back to a less precise `gettime64`-based read path.
- `ptp_convert_timestamp()` returns zero time if no matching virtual clock is found or if locking is interrupted, which callers must interpret carefully.
- The cyclecounter mask is 32 bits while parent cycles are represented as nanoseconds; refresh work prevents excessive deltas from accumulating.
- Hash operations require RCU synchronization before freeing virtual clocks.

## Test/Build Signals

- Build signal: virtual clock code must link with PTP core and, for built-in PTP, export discovery/conversion symbols.
- Sysfs signal: increasing `n_vclocks` should register child devices named `ptpX_virt`.
- Operation signal: virtual clock settime, adjtime, adjfine, gettime/gettimex, and cross-timestamp should affect only the virtual clock, not the parent PHC.
- Conversion signal: `ptp_convert_timestamp()` should translate parent hardware timestamps to virtual time for existing virtual clock indices.
