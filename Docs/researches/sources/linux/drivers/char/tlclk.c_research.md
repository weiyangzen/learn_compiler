# Research: sources/linux/drivers/char/tlclk.c

## Purpose
Implements telecom clock support for the Intel NetStructure MPCBL0010 platform, exposing a misc device for alarm/event reads and a sysfs control surface for clock selection, output enables, filtering, reset, and hardware switching.

## Important APIs/Data Structures
- `struct tlclk_alarms`: cumulative alarm/event counters returned to readers.
- `tlclk_read()`: blocking read of the current alarm snapshot.
- `tlclk_interrupt()`: hardware IRQ handler that updates counters, triggers wakeups, and schedules switchover validation.
- `switchover_timer` / `switchover_timeout()`: deferred confirmation logic for holdover-triggered clock switchover.
- Large set of `DEVICE_ATTR()` handlers for direct register programming through sysfs.
- `tlclk_miscdev` and `tlclk_fops`: misc-device interface for event reads.

## Control Flow
- `tlclk_init()` reads the IRQ number from hardware, allocates the alarm state, registers a char major, reserves the I/O region, validates the platform by rejecting IRQ value `0x0f`, initializes the switchover timer, registers the misc device, and creates a faux device with the sysfs attribute group.
- `tlclk_open()` enforces single-user access, clears pending IRQ state, and requests the nonshared hardware interrupt.
- `tlclk_interrupt()` reads and clears interrupt cause bits, updates alarm counters for primary/secondary loss, recovery, holdover, and PLL sync changes, and either wakes readers immediately or arms `switchover_timer` for delayed switchover determination.
- `tlclk_read()` blocks until `got_event` is set, copies the entire `struct tlclk_alarms`, zeroes the counters, and resets the event flag.
- Sysfs store handlers parse hex integers and set specific port bits under `event_lock`.

## Dependencies
- Depends on raw I/O port access at fixed addresses `TLCLK_REG0..7`, a BIOS-programmed interrupt number, misc core, faux device support, and timers/IRQs.
- Uses both a mutex for reader/open serialization and a spinlock for register/counter access.

## Integration Points
- User ABI is split:
  - `/dev/telco_clock` for event/alarm consumption,
  - sysfs attributes under the faux device for register-level control.
- The faux device provides an organized sysfs namespace without a discovered physical bus device.

## Risks
- The driver directly twiddles hardware control bits from sysfs without much validation beyond basic parsing.
- It assumes one system-wide device and one active client; `useflags` enforces that policy.
- Event semantics depend on delayed timer verification for holdover switchover, so timing regressions can change observed counters.

## Test/Build Signals
- Registered by `module_init(tlclk_init)`.
- Successful initialization depends on fixed I/O resource reservation and a platform-specific IRQ value programmed by BIOS.
- No dedicated tests are present; the sysfs surface and alarm read path are the main integration signals.
