# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBDefs.h

## Purpose

`DNBDefs.h` defines foundational debugserver types, constants, states, event masks, log masks, register metadata structures, stop reasons, memory permissions, image/region/profile descriptors, and callback types used throughout the DNB layer.

## Important APIs and Data Structures

- Nub scalar types include `nub_addr_t`, `nub_size_t`, `nub_process_t`, `nub_thread_t`, `nub_event_t`, and `nub_bool_t`.
- State/event/log constants include `nub_state_t`, `NUB_STATE_IS_RUNNING`, `NUB_STATE_IS_STOPPED`, process event bits, and `LOG_*` masks.
- Register structures include `DNBRegisterInfo`, `DNBRegisterSetInfo`, and `DNBRegisterValue`.
- Execution/stop structures include `DNBThreadResumeAction` and `DNBThreadStopInfo`.
- Memory and binary descriptors include `DNBMemoryPermissions`, `DNBSegment`, `DNBExecutableImageInfo`, `DNBRegionInfo`, `DNBProfileDataScanType`, and `DNBBinaryInformationLevel`.
- Callback typedefs define name-to-address, shared-library info, and logging callbacks.

## Control Flow

There is no runtime control flow. Preprocessor branches select 32-bit or 64-bit `nub_addr_t` based on host architecture, with a 64-bit fallback for unknown architectures. Macro predicates classify running and stopped process states.

## Dependencies

The file depends on standard C/C++ headers, `uuid_t`, system limits, POSIX process types, and architecture preprocessor macros.

## Integration Points

Nearly every DNB/debugserver source includes this header. It is the type contract between `DNB.h`, `MachProcess`, architecture plugins, breakpoint/watchpoint handling, logging, register metadata, and remote protocol code.

## Risks

`nub_addr_t` is selected from the debugserver host architecture, not directly from the inferior, so cross-architecture assumptions must be handled elsewhere. `DNBRegisterValue` contains large fixed-size arrays for SME ZA support, making stack or by-value usage expensive. Log and event masks are fixed-width bitfields, so additions must avoid collisions.

## Test and Build Signals

Signals include successful compilation across supported host architectures, correct invalid sentinel values, remote register descriptions matching `DNBRegisterInfo`, stop-reason packet correctness, memory-region reporting, profiling packet behavior, and logging mask selection through debugserver options.
