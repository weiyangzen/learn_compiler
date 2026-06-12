# Research: sources/linux/include/linux/apm-emulation.h

## Purpose
This header defines the architecture-independent interface for emulating APM power status and event delivery on machines that do not necessarily use a real x86 APM BIOS.

## Important APIs and Data Structures
`struct apm_power_info` contains AC-line status, battery status, battery flags, battery life, remaining time, and time units. The header defines symbolic values for online/offline/backup AC state, high/low/critical/charging battery status, battery flags, and minute/second/unknown units. `apm_get_power_status` is an external function pointer supplied by machine code. `apm_queue_event(apm_event_t event)` queues suspend-related APM events.

## Control Flow
Machine-specific code fills `apm_power_info` through the registered `apm_get_power_status` callback. Event producers call `apm_queue_event()` with APM suspend events, and the emulation layer later exposes them to APM consumers.

## Dependencies
The header includes `linux/apm_bios.h`, which brings in APM event and BIOS-facing definitions. It relies on platform code to install the power-status callback.

## Integration Points
This is the bridge between architecture or machine power reporting and the legacy APM userspace/API layer. Integrations include ARM-era APM emulation and any subsystem wanting to report suspend or critical-suspend events through APM semantics.

## Risks
Fields left unset default elsewhere, so callback implementations must know which values are meaningful. The status model is legacy and lossy compared with modern power-supply infrastructure. Event queuing is limited to APM-style events and should not be treated as a general power-management notifier.

## Test and Build Signals
Build coverage comes from APM emulation users. Runtime signals include correct `/proc/apm`-style values where applicable, sane unknown defaults, and event delivery for suspend paths without corrupting battery status.
