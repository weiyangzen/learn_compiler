# Research: sources/llvm-project/lldb/source/Target/ThreadPlanCallFunctionUsingABI.cpp

## Purpose

`ThreadPlanCallFunctionUsingABI.cpp` specializes function-call plans for calls prepared directly through the target ABI rather than through JIT-produced call code.

## Important APIs/Data Structures

`ThreadPlanCallFunctionUsingABI` derives from `ThreadPlanCallFunction` and stores an LLVM return type. Its constructor accepts an LLVM prototype, LLVM return type, and `ABI::CallArgument` array.

## Control Flow

The constructor initializes the base call-function plan in its lightweight form, reuses `ConstructorSetup` to validate process/ABI, stack, entry point, and checkpoint state, then calls `ABI::PrepareTrivialCall` with the LLVM prototype and ABI call arguments. On success it logs register state and marks the plan valid. `SetReturnValue` asks the ABI to produce a return `ValueObject` from the LLVM return type.

## Dependencies

The file depends on `Address`, `Process`, `RegisterContext`, `Target`, `Thread`, stream/log utilities, LLVM type objects, and the ABI APIs used for direct call preparation and return decoding.

## Integration Points

It reuses all stop, teardown, breakpoint, and restore behavior from `ThreadPlanCallFunction`. Expression or utility call sites that have ABI-level prototypes can instantiate this variant instead of a JIT-call form.

## Risks

The ABI must correctly interpret the provided LLVM prototype and argument list. A mismatch between prototype, argument values, and return type can produce incorrect register/stack setup or return decoding. Constructor failure leaves the base takedown path responsible for restoring any saved register state.

## Test/Build Signals

Build signals include ABI overload availability for `PrepareTrivialCall` and `GetReturnValueObject` with LLVM type inputs. Tests should cover direct ABI calls with scalar and aggregate-like returns, invalid ABI/prototype setup, and state restoration on failed preparation.
