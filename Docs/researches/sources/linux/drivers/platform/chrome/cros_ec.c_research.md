# Research: sources/linux/drivers/platform/chrome/cros_ec.c

## Purpose
This file implements the shared ChromeOS EC core registration, event dispatch, and PM lifecycle helpers used by bus-specific EC transports. It creates child `cros-ec-dev` platform devices and centralizes MKBP event handling and host sleep-event commands.

## Important APIs/Data Structures
Public APIs are `cros_ec_device_alloc()`, `cros_ec_register()`, `cros_ec_unregister()`, `cros_ec_irq_thread()`, and PM helpers such as `cros_ec_suspend_prepare()`, `cros_ec_suspend_late()`, `cros_ec_resume_early()`, and `cros_ec_resume_complete()`. Static platform data `ec_p` and `pd_p` identify the main EC and passthrough PD child instances.

## Control Flow
Transport drivers allocate `struct cros_ec_device`, fill transport callbacks and metadata, then call `cros_ec_register()`. Registration continues RWSIG if needed, queries EC capabilities, requests IRQs when present, registers main and optional PD child platform devices, populates OF children, clears sleep state, and installs an interface-ready notifier when MKBP is supported. IRQ top-half records event time and wakes the threaded handler, which drains EC events through `cros_ec_get_next_event()` and notifies listeners. PM helpers send host sleep events and manage IRQ wake/disable/enable sequencing.

## Dependencies
The core depends on Chrome EC protocol helpers from `cros_ec_proto`, platform devices, interrupts, OF population, suspend/PM wakeup APIs, notifier chains, and platform data command definitions.

## Integration Points
Bus transports such as I2C, ISHTP, LPC, SPI, UART, and RPMSG call into this file. Child drivers bind to the registered `cros-ec-dev` platform devices. Event consumers register on `ec_dev->event_notifier` or `panic_notifier`.

## Risks
Registration failure cleanup unregisters `ec_dev->ec` and `ec_dev->pd` unconditionally; callers rely on platform unregister tolerating null/error states. Event handling depends on protocol helpers correctly setting `wake_event` and `ec_has_more_events`. PM sequencing differs by transport, so bus drivers must call the right prepare/late/early/complete variants.

## Test/Build Signals
Build is controlled by `CONFIG_CROS_EC`, which selects protocol helpers. Runtime validation comes from successful transport registration, creation of `cros-ec-dev` children, MKBP event fanout, host sleep-event behavior, and suspend/resume paths.
