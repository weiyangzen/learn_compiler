# Research: sources/icecream/services/platform.cpp

## Purpose
`platform.cpp` computes a stable platform string that Icecream can use to match compile environments and remote hosts.

## Important APIs/Data Structures
- `determine_platform_once()` builds the platform string from `uname()`.
- `determine_platform()` memoizes the result in a function-local static and returns it by reference.

## Control Flow
- The code calls `uname()`, then treats Darwin specially by appending the major release number to `Darwin`.
- Linux returns only `machine`; non-Linux systems return `sysname_machine`.
- Any spaces are stripped before the result is cached.

## Dependencies
- `<sys/utsname.h>` for system identity.
- `logging.h` for `uname()` failure reporting.
- `platform.h` for the declaration.

## Integration Points
- `CompileJob` constructor in `job.cpp` uses this helper to default `m_target_platform`.
- Environment matching and scheduler logic outside the listed subset likely use the same canonical string.

## Risks
- Linux intentionally omits the OS name, so architecture collisions across Linux variants are possible by design.
- Failure handling throws string-like exceptions, which is a brittle pattern in mixed C/C++ service code.
- The result is cached for process lifetime, so runtime platform changes are impossible to observe.

## Test/Build Signals
- No direct tests are listed.
- Build depends on `uname` availability and successful C/C++ interop around the header inclusion.
