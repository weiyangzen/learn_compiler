# Research: sources/linux/drivers/pci/hotplug/ibmphp_hpc.c

## Purpose

This file implements low-level IBM Hot Plug Controller access and polling. It abstracts ISA I/O ports, PCI config-space controllers, and Winnipeg/I2C controllers behind common slot read/write operations, serializes hardware access, and runs a polling thread that converts hardware status/latch changes into IBM hotplug slot updates.

## Important APIs/Data Structures

- `ibmphp_hpc_readslot()` reads controller, slot, extended-slot, bus, revision, option, and latch status and optionally updates the in-memory `struct slot`.
- `ibmphp_hpc_writeslot()` issues controller commands such as slot power, attention LED, IRQ, and bus-mode changes.
- `ibmphp_lock_operations()` and `ibmphp_unlock_operations()` serialize higher-level operations against the polling thread through `operations_mutex`.
- `ibmphp_hpc_start_poll_thread()` and `ibmphp_hpc_stop_poll_thread()` manage the `hpc_poll` kernel thread.
- Internal accessors `ctrl_read()` and `ctrl_write()` dispatch to ISA, PCI config, or I2C/Winnipeg register operations based on `controller->ctlr_type`.
- Command-index helpers `hpc_writecmdtoindex()` and `hpc_readcmdtoindex()` translate logical commands into controller register indexes.

## Control Flow

- I2C/Winnipeg reads and writes program operation setup, message buffer, master-control, and status registers, swapping register data with `swab32()` and polling for completion/error bits.
- For every public read or write, the code validates pointers and command/index mapping, takes `sem_hpcaccess`, maps the Winnipeg BAR when needed, waits for the controller to stop working, performs the operation, waits for completion when required, unmaps, and releases the lock.
- The polling thread alternates between quick latch-register polling and full slot polling. It takes `operations_mutex` while touching hardware, sleeps outside the lock, and periodically checks all slots.
- `process_changeinstatus()` compares an updated slot against a saved copy. Power, attention, presence, latch, and blinking-attention changes trigger `ibmphp_update_slot_info()`, while unsafe power-good or latch transitions can call `ibmphp_do_disable_slot()`.
- `process_changeinlatch()` expands latch-register bit changes into per-slot full status reads and then delegates to `process_changeinstatus()`.

## Dependencies

- Depends on controller and slot structures, command constants, and bitfield helpers from `ibmphp.h`.
- Uses kernel mutexes, completions, kthreads, sleeps, PCI config access, port I/O, and MMIO mapping.
- Calls topology helpers from the EBDA layer, including `ibmphp_get_bus_index()`, `ibmphp_get_total_controllers()`, and `ibmphp_get_slot_from_physical_num()`.
- Calls higher-level IBM slot operations `ibmphp_do_disable_slot()` and `ibmphp_update_slot_info()` when hardware changes require user-visible state updates.

## Integration Points

- `ibmphp_ebda.c` calls `ibmphp_hpc_readslot(READ_ALLSTAT)` while building slot objects so initial status is available before hotplug registration.
- IBM core enable/disable paths call `ibmphp_hpc_writeslot()` to change power, LEDs, bus modes, and controller IRQ state.
- `ibmphp_pci.c` relies on bus-mode changes coordinated by this layer before configuring inserted devices.
- The polling thread is the event source for hardware without interrupt-driven hotplug delivery.

## Risks

- Hardware access is timeout-based and many loops sleep in seconds; a wedged controller can delay hotplug operations for up to the configured timeout windows.
- `ibmphp_hpc_stop_poll_thread()` takes operation locks after `kthread_stop()` and waits on `exit_complete`; lock ordering must remain compatible with the polling thread.
- The latch bit mapping uses physical slot numbers directly as shift counts, so it assumes controller slot numbering fits the low latch register layout.
- I2C MMIO mapping is performed per operation, and missing `ioremap()` failure handling would make later register access unsafe.
- Polling and command paths both update `struct slot` fields, so all callers must respect `operations_mutex` when performing multi-step state changes.

## Test/Build Signals

- Build signal: this file requires IBM hotplug command macros such as `READ_ALLSTAT`, `HPC_SLOT_ON`, `CTLR_WORKING()`, and slot status bit helpers from `ibmphp.h`.
- Runtime signal: successful `ibmphp_hpc_start_poll_thread()` creates the `hpc_poll` kernel thread.
- Hardware signal: read/write failures surface as `HPC_ERROR`, `-EINVAL`, `-EFAULT`, or timeout debug messages.
- Behavioral signal: latch or presence changes should eventually call `ibmphp_update_slot_info()` and, for unsafe removal, `ibmphp_do_disable_slot()`.
