# Research: sources/linux/arch/um/include/shared/timetravel.h

## Purpose
- Defines the shared UML host/kernel contract for `timetravel.h`, so both sides of the architecture can agree on ABI, helpers, or address-space conventions.

## Important APIs/Data Structures
- Key types include declared enums `time_travel_mode`.
- Primary callable surface includes `time_travel_print_bc_msg`, `_time_travel_print_bc_msg`.
- Important constants/macros include `_UM_TIME_TRAVEL_H_`, `time_travel_mode`, `time_travel_should_print_bc_msg`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `time_travel_print_bc_msg`, with all execution happening in the including compilation unit.

## Dependencies
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
