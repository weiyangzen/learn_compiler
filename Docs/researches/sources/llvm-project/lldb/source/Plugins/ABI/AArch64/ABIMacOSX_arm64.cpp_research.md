# Research: sources/llvm-project/lldb/source/Plugins/ABI/AArch64/ABIMacOSX_arm64.cpp

## Purpose
Implements the Darwin/macOS arm64 ABI plugin. It handles plugin creation, trivial calls, argument extraction, return-value read/write, volatile register classification, pointer-auth/top-byte address normalization, and plugin registration.

## Important APIs and Data Structures
- `CreateInstance` selects Apple `aarch64` and `aarch64_32` triples.
- `PrepareTrivialCall` writes up to eight simple args into x0-x7, sets LR, SP, and PC.
- `GetArgumentValues` extracts integer/pointer/reference arguments from registers or stack.
- `SetReturnValueObject` writes scalar, pointer, float, and vector return values into x0/x1 or v0.
- `LoadValueFromConsecutiveGPRRegisters` reconstructs small aggregates/homogeneous aggregates from GPR/SIMD registers.
- `GetReturnValueObjectImpl` reads return values into `ValueObjectConstResult`.

## Control flow
Creation checks vendor and architecture before constructing with MC register info. Trivial calls fail if there are more than eight args or required register writes fail. Return setting inspects compiler type flags and byte size, routing integers/pointers to x registers and floating/vector data to v0. Return reading mirrors ABI register conventions and handles small structs/classes through the aggregate loader. Address fixing applies TBI/PAC masks and high-memory masks from the process.

## Dependencies
Depends on `ABIMacOSX_arm64.h`, LLVM triple helpers, plugin manager, module/value/process/register/thread/target utilities, logging, `RegisterValue`, `Scalar`, `Status`, and `ValueObjectConstResult`.

## Integration points
Registered through `PluginManager` as `ABIMacOSX_arm64`; selected by LLDB for Apple arm64 targets. Expression evaluation, function calls, return-value inspection/modification, unwinding volatility decisions, and address normalization all depend on this plugin.

## Risks
Complex float returns and integer returns longer than 128 bits are unsupported. Darwin stack-based return reconstruction is explicitly unavailable for return values because x8 is not restored on return. `GetReturnValueObjectImpl` has an outer `if (*byte_size <= 8)` that appears to make the `case 16` uint128 path unreachable. Address-mask behavior is security/ABI-sensitive and must be tested with PAC/TBI/high-memory cases.

## Test/build signals
Tests should cover plugin selection for Apple arm64 triples, trivial expression calls with 0-8 args, argument extraction from registers/stack, scalar/float/vector/aggregate return values, unsupported return diagnostics, volatile register classification, and PAC/TBI address fixing.
