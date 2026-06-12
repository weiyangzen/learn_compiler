# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/clock.h

## Purpose
This header declares the nVHE tracing clock API and provides no-op stubs when EL2 tracing is disabled.

## Important APIs/Data Structures
- Declares `trace_clock_update()` and `trace_clock()`.
- Uses `CONFIG_NVHE_EL2_TRACING` to select real declarations or inline stub implementations.

## Control Flow
- In tracing builds, callers link against the implementation in `nvhe/clock.c`.
- Otherwise all updates are ignored and reads return zero.

## Dependencies
- Includes `asm/kvm_hyp.h` and standard integer types.

## Integration Points
- Hyp tracing infrastructure uses this API to timestamp remote events.

## Risks
- Callers must tolerate zero timestamps when tracing is disabled.

## Test/Build Signals
- The configuration split is compile-time only; incorrect linkage would surface immediately at build time.
