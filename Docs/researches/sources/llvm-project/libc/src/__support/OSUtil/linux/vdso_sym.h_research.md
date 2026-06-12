# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/vdso_sym.h

## Purpose
This header declares the architecture-independent vDSO symbol enum and maps each enum member to the function-pointer type expected by callers.

## Important APIs/Data Structures
Important APIs/data structures are `enum class VDSOSym`, `dispatcher<sym>()`, and `VDSOSymType<sym>`. Symbols include `ClockGetRes`, `ClockGetTime`, `ClockGetTime64`, `FlushICache`, `GetCpu`, `GetRandom`, `GetTimeOfDay`, `RTSigReturn`, `RiscvHwProbe`, `Time`.

## Control Flow
Control flow is compile-time `if constexpr` dispatch: each `VDSOSym` selects a null pointer of the desired function type, and `decltype` turns that into a reusable type alias.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/types/clock_t.h", "hdr/types/clockid_t.h", "hdr/types/struct_timespec.h", "hdr/types/struct_timeval.h", "hdr/types/time_t.h"; libc support headers "src/__support/common.h"; system/compiler headers <stddef.h> // For size_t..

## Integration Points
Integration point is `TypedSymbol<sym>` in `linux/vdso.h`, which uses `VDSOSymType<sym>` to cast resolved addresses before calling them.

## Risks
Risks: any mismatch between dispatcher signatures and kernel vDSO ABI corrupts calls at runtime; forward-declared kernel structs must remain layout-compatible with the actual ABI users.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
