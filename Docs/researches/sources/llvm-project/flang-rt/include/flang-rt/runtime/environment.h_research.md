# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/environment.h

## Purpose

`environment.h` declares the global runtime execution environment, including command-line/environment capture, environment-variable driven defaults, conversion modes, runtime debugging flags, and CUDA-related settings.

## Important APIs/Data Structures

- `Convert` enumerates external unformatted byte-conversion modes.
- `GetConvertFromString` parses conversion names.
- `ExecutionEnvironment` stores `argc`, `argv`, `envp`, formatting defaults, conversion flags, STOP behavior, UTF-8 defaults, allocation/deallocation checks, stream truncation, debug flags, and CUDA settings.
- `RTNAME(RegisterConfigureEnv)` registers pre/post configuration callbacks.
- `executionEnvironment` is the exported global instance.

## Control Flow

`Configure` initializes process arguments and environment-derived defaults, optionally invoking registered callbacks. Runtime components then read global fields to decide formatting, rounding, conversion, STOP messages, allocation behavior, and offload settings.

## Dependencies

It depends on Flang optional support, decimal rounding definitions, entry-name macros, generated endian macros, and an external `EnvironmentDefaultList` type.

## Integration Points

Program startup calls `ProgramStart`, which configures this environment. I/O connection and formatting code consult it for line lengths, default rounding, UTF-8, stream truncation, and conversion behavior.

## Risks

Global mutable state must be initialized before runtime services use it. Environment variable parsing affects broad behavior and can be host-specific. Endianness must be known at compile time or the header errors out.

## Test/Build Signals

Build signals include correct generated endian definitions. Runtime tests should cover environment defaults, registered callbacks, `FORT_CONVERT`, `NO_STOP_MESSAGE`, UTF-8 defaults, allocation flags, and CUDA environment options.
