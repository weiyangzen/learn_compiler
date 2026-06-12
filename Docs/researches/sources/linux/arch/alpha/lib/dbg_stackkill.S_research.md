# Research: sources/linux/arch/alpha/lib/dbg_stackkill.S

## Purpose
Implements a debugging `_mcount` that poisons unused kernel stack space with `0xdeadbeefdeadbeef` to expose uninitialized local-variable usage.

## Important APIs/Data Structures
- Global function: `_mcount`.
- Uses `STACK_SIZE` and `TASK_SIZE`.

## Control Flow
The routine constructs the poison pattern, computes the base of the current task stack, then walks from the task-struct boundary up to the current stack pointer storing the poison value. It returns once the filled range reaches the live stack pointer.

## Dependencies
- Generated Alpha asm offsets and stack-layout constants.

## Integration Points
- Debug/profiling builds can use it as `_mcount` to aggressively mark stack slack.

## Risks
- Adds heavy overhead and intentionally mutates stack contents, so it is only appropriate in specialized debug builds.
- Wrong stack-bound calculations would corrupt live data instead of unused space.

## Test/Build Signals
- Build resolves `_mcount`, `STACK_SIZE`, and `TASK_SIZE`.
- Runtime signal is easier detection of uninitialized stack usage, at the cost of performance.
