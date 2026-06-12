# Research: sources/linux/drivers/platform/x86/intel/telemetry/debugfs.c

## Purpose
Implements the legacy Intel SoC Telemetry debugfs interface for Apollo Lake style PSS/IOSS/S0ix state reporting, trace verbosity control, and suspend residency snapshots.

## Important APIs/Data Structures
Static event id constants and descriptor arrays map PSS idle, PCS blocked, LTR, wakeup, IOSS D0ix, and power-gate events to human-readable labels. `struct telemetry_debugfs_conf` bundles debugfs configuration. Debugfs show/write handlers expose PSS states, IOSS states, SoC states, S0ix residency, and trace verbosity.

## Control Flow
Init matches supported CPUs, verifies required telemetry events, creates debugfs files, and registers a PM notifier. Show handlers call telemetry core APIs to read event logs and counters, then parse bitfields using descriptor arrays. Suspend prepare records S0ix counters/residencies and enables resume comparison; suspend exit reads updated values and prints success/failure diagnostics.

## Dependencies
Uses debugfs, seq_file helpers, PM notifier callbacks, x86 CPU matching, telemetry core APIs, event-log structures, and trace verbosity operations.

## Integration Points
Consumes `core.c` exported APIs and requires `pltdrv.c` to have registered real platform operations. User space and developers inspect telemetry under debugfs for SoC idle and low-power-state analysis.

## Risks
Debugfs output depends on platform-specific event ids and fixed descriptor tables. Telemetry event read failures can produce incomplete state reports. PM notifier state is global and assumes suspend callbacks occur in the expected order.

## Test/Build Signals
Runtime signals include debugfs file creation, valid PSS/IOSS/SoC state output, trace verbosity read/write behavior, and suspend logs comparing S0ix residency deltas. Build requires debugfs and telemetry API symbols.
