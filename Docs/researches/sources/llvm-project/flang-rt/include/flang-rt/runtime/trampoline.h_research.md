# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/trampoline.h

## Purpose

`trampoline.h` declares internal constants and data layout for a W^X-compliant trampoline pool used to call nested procedures with static-chain state.

## Important APIs/Data Structures

`trampoline::TrampolineData` stores paired callee and static-chain addresses. `kDefaultPoolSize`, `kTrampolineStubSize`, and `kNestRegister` describe platform-specific stub allocation and static-chain register choices.

## Control Flow

The implementation pairs writable `TrampolineData` entries with executable stubs. A stub loads its data entry, places the static chain in the architecture's nest register, and branches to the callee.

## Dependencies

The header only depends on fixed-width and size types; architecture selection is controlled by preprocessor checks for x86-64, AArch64, PowerPC64, or fallback.

## Integration Points

The host-only runtime trampoline implementation includes this header when allocating and generating trampoline stubs, with `FLANG_TRAMPOLINE_POOL_SIZE` able to override the default pool size.

## Risks

Stub size and register constants must match generated machine code exactly. Unsupported architectures use a generic size and register zero, which is a placeholder unless the implementation supports it. W^X separation relies on paired regions staying synchronized.

## Test/Build Signals

Build signals are successful compilation on supported architectures. Runtime tests should verify nested procedure callbacks, pool sizing, static-chain delivery, and execution under W^X memory policies.
