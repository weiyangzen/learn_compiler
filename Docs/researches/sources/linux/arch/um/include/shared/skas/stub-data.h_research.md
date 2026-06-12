# Research: sources/linux/arch/um/include/shared/skas/stub-data.h

## Purpose
- Defines the data structures shared with the SKAS stub page, including deferred syscall records, signal-handling scratch state, and futex handshakes.

## Important APIs/Data Structures
- Key types include declared structs `stub_init_data`, `stub_syscall`, `stub_data` and declared enums `stub_syscall_type`.
- Important constants/macros include `FUTEX_IN_CHILD`, `FUTEX_IN_KERN`, `STUB_NEXT_SYSCALL`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `linux/compiler_types.h`, `as-layout.h`, `sysdep/tls.h`, `sysdep/stub-data.h`, `mm_id.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/compiler_types.h`, `as-layout.h`, `sysdep/tls.h`, `sysdep/stub-data.h`, `mm_id.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
