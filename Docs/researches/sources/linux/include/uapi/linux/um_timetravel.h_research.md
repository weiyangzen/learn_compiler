# Research: sources/linux/include/uapi/linux/um_timetravel.h

## Purpose
This header defines the User-Mode Linux time-travel protocol between a UML instance and a scheduling calendar/controller, including socket messages and a shared-memory scheduling optimization.

## Important APIs/Data Structures
`struct um_timetravel_msg` carries operation, sequence, and time. `enum um_timetravel_ops` includes ACK, START, REQUEST, WAIT, GET, UPDATE, RUN, FREE_UNTIL, GET_TOD, and BROADCAST. Shared-memory support uses `UM_TIMETRAVEL_SCHEDSHM_VERSION`, capability and flag enums, `union um_timetravel_schedshm_client`, and `struct um_timetravel_schedshm` with a page-aligned header and dynamic clients array.

## Control Flow
A client starts a connection, requests time to run, waits for a RUN grant, updates or queries controller time, and may use shared memory to avoid messages for common current-time and scheduling state. START ACK may pass shared memory and log file descriptors.

## Dependencies
It includes `linux/types.h`.

## Integration Points
It integrates UML time control, simulation controllers, socket fd passing, and shared-memory coordination among multiple simulated components.

## Risks
Shared-memory fields have strict writer ownership and natural-alignment assumptions. Sequence numbers must be checked for message ACKs, and clients must handle unsupported shared-memory versions by falling back.

## Test/Build Signals
Build signals include structure layout and enum visibility. Runtime signals include deterministic scheduling, matching ACK sequence values, valid fd passing after START, and coherent shared-memory `current_time`/`free_until` updates.
