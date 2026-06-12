# Research: sources/linux/drivers/char/ipmi/ipmi_si_intf.c

## Purpose
This file is the shared transport engine for IPMI system interfaces using KCS, SMIC, or BT. It turns a discovered register block plus state-machine implementation into a live `ipmi_smi`, manages interrupt/poll/timer driving, performs low-level BMC detection and quirks, exposes SI-specific stats/sysfs data, and coordinates subsystem-wide initialization and cleanup.

## Important APIs and Data Structures
- `struct smi_info`: per-interface runtime state containing the state-machine instance, selected SI handlers, `si_sm_io` register accessors, timers, optional `kipmi` thread, current/waiting messages, global-enable quirks, event flags, stats, and linked-list membership.
- `enum si_intf_state`: internal state machine for side transactions such as fetching flags, events, messages, and global enables.
- Exported SI descriptors `si_to_str[]`, `ipmi_kcs_si_info`, `ipmi_smic_si_info`, and `ipmi_bt_si_info`.
- Core exported APIs:
  - `ipmi_si_add_smi()`
  - `ipmi_si_remove_by_dev()`
  - `ipmi_si_remove_by_data()`
  - `ipmi_si_irq_handler()`
  - `ipmi_std_irq_setup()`
  - `ipmi_irq_finish_setup()`
  - `ipmi_irq_start_cleanup()`
- Internal transport callback table `handlers` passed to `ipmi_register_smi()`, including `sender`, `request_events`, `set_need_watch`, `set_maintenance_mode`, `set_run_to_completion`, `flush_messages`, and `poll`.

## Control Flow
- Global init `init_ipmi_si()` runs hardcoded discovery first, then platform/PCI/LS2K/parisc discovery hooks, and finally tries to initialize every queued `smi_info`, preferring interfaces with IRQs before purely polled duplicates.
- Discovery backends call `ipmi_si_add_smi()` with a populated `si_sm_io`. The function rejects firmware duplicates when a hardcoded address exists, selects default I/O setup helpers if necessary, allocates `smi_info`, resolves duplicates, and if the subsystem is already initialized immediately calls `try_smi_init()`.
- `try_smi_init()` selects the protocol handler set (`kcs_smi_handlers`, `smic_smi_handlers`, or `bt_smi_handlers`), allocates the protocol-private state machine, sets up IO mappings, performs low-level detect, issues `GET_DEVICE_ID`, installs OEM and transaction quirks, probes broken IRQ behavior, attempts to enable the event buffer, starts a flag-clear transaction, creates sysfs stats, and registers the resulting transport with the generic message handler.
- The live transport is driven by `smi_event_handler()`, which advances the protocol state machine, completes transactions, handles attentions, fetches message flags, receives queued inbound messages or events, toggles BMC global enables, and enters or recovers from a “hosed” state on protocol failure.
- Outbound sends enter through `sender()`, which either queues the message as `waiting_msg` or, in run-to-completion mode, leaves it for `flush_messages()` to drive synchronously.
- Progress is made by one or more mechanisms:
  - `ipmi_si_irq_handler()` on hardware interrupts
  - `smi_timeout()` via per-interface timer
  - `ipmi_thread()` for busy wait / polling acceleration on non-BT non-IRQ interfaces
  - `poll()` for panic-time or generic polled driving
- Requests for asynchronous event retrieval set flags through `request_events()` and `set_need_watch()`, which cause timer/thread wakeups and eventual event-buffer transactions.
- `shutdown_smi()` removes sysfs state, disables IRQs and timers, stops the thread, waits for in-flight protocol work to quiesce, disables receive interrupts in the BMC where possible, cleans up the state-machine backend and IO mappings, and clears device bindings.
- Module exit unwinds discovery backends, unregisters every live SMI, and removes hardcoded/hotmod-created platform devices.

## Dependencies
- Generic IPMI core registration and message APIs from `<linux/ipmi_smi.h>`.
- Protocol engine backends from `ipmi_si_sm.h` and corresponding KCS/SMIC/BT handler implementations.
- Discovery helpers declared in `ipmi_si.h` and implemented in platform-, PCI-, LS2K-, hardcode-, hotmod-, or parisc-specific files.
- Core kernel mechanisms: kthreads, timers, interrupts, sysfs attribute groups, notifier chains, and standard locking primitives.

## Integration Points
- Serves as the glue between low-level discovered SI resources and the generic message handler in `ipmi_msghandler.c`.
- Exposes removal helpers consumed by hotmod and platform code.
- Publishes per-device sysfs attributes such as `type`, `interrupts_enabled`, timeout counts, event counts, and a parsable `params` line.
- Supports hardware-specific quirks, including Dell OEM-data reinterpretation and BT `GET_SDR` size interception, through notifier and handler hooks.

## Risks
- State management is complex because the transport multiplexes user traffic with driver-owned maintenance commands (`GET_MSG_FLAGS`, `READ_EVENT_MSG_BUFFER`, global-enable reads/writes). Bugs can starve user requests or leave the driver in `SI_HOSED`.
- Duplicate detection and address-source precedence are policy-heavy; incorrect behavior can prefer a worse firmware source or hide a valid interface.
- Broken-IRQ mitigation writes BMC global enables and compensates for devices that ignore or reject those bits; incorrect quirk detection can degrade performance or lose interrupts.
- Sysfs stats and device-group lifetime are tied to transport registration. Any mismatch during partial init or shutdown can leak device state.
- The optional busy-wait `kipmi` thread can consume CPU heavily if tuning or state transitions are wrong.

## Test/Build Signals
- Build signals: module parameters `force_kipmid`, `unload_when_empty`, and `kipmid_max_busy_us`; module alias `platform:dmi-ipmi-si`; exported helper symbols used by multiple discovery backends.
- Runtime signals include detailed logs for detection failures, missing BMCs, broken IRQ compensation, event-buffer enablement issues, and successful interface initialization.
- Meaningful tests would cover KCS/SMIC/BT initialization, IRQ vs polled paths, duplicate suppression, event-buffer fetching, hosed-state recovery, hotmod removal, and shutdown while messages are in flight.
