# Research: sources/linux/kernel/trace/rv/Kconfig

## Purpose
`rv/Kconfig` defines the main configuration surface for the kernel Runtime Verification subsystem. It enables RV infrastructure, shared monitor event options, monitor families, per-task monitor limits, and optional reaction mechanisms such as printk and panic.

## Important APIs/Data Structures
- `config RV` is the main `menuconfig` option and selects `TRACING`.
- Event feature toggles include `RV_MON_EVENTS`, `RV_MON_MAINTENANCE_EVENTS`, `DA_MON_EVENTS_IMPLICIT`, `DA_MON_EVENTS_ID`, `LTL_MON_EVENTS_ID`, `HA_MON_EVENTS_IMPLICIT`, and `HA_MON_EVENTS_ID`.
- Monitor type toggles include `RV_LTL_MONITOR` and `RV_HA_MONITOR`.
- `RV_PER_TASK_MONITORS` sets the maximum number of simultaneous per-task RV monitors.
- `source` statements include Kconfig files for individual monitor groups.
- `RV_REACTORS`, `RV_REACT_PRINTK`, and `RV_REACT_PANIC` configure reaction support.

## Control Flow
Kconfig evaluation starts with foundational hidden booleans for event and monitor types. Enabling `RV` exposes the runtime verification menu and pulls in tracing support. The file then includes scheduler, rtapp, deadline, stall, and other monitor Kconfig fragments in a fixed order. If reactors are enabled, printk and panic reactors default to enabled and depend on the reactor framework.

## Dependencies
- The broader Kconfig language and kernel tracing configuration.
- Individual monitor Kconfig files under `kernel/trace/rv/monitors/...`.
- Runtime Verification documentation referenced in help text.
- Reactor implementation files selected later by the RV Makefile.

## Integration Points
- Controls which RV objects are built by `kernel/trace/rv/Makefile`.
- Provides common hidden symbols that monitor Kconfig files can select to request generated event support.
- Establishes extension points through comments for adding new scheduler, rtapp, deadline, or generic monitors.
- Reactor options determine whether monitor exceptions can be routed to printk or panic behavior.

## Risks
- Monitor source order matters for menu organization and discoverability.
- Hidden event symbols are selected by monitor configs; incorrect selection can omit required trace events or build unused event code.
- `RV_REACT_PRINTK` and `RV_REACT_PANIC` default to enabled when reactors are enabled, so enabling RV reactors may add stronger runtime behavior than expected.
- `RV_PER_TASK_MONITORS` is range-limited to 1 through 8; monitor code must honor this capacity.

## Test/Build Signals
- `make oldconfig` or menuconfig should show `Runtime Verification` and the included monitor choices.
- Enabling `CONFIG_RV` should select tracing and cause RV core objects to build.
- Enabling individual monitor configs should select the required hidden event and monitor-type symbols.
- Enabling reactors should include printk and panic reactor build targets through the corresponding config symbols.
