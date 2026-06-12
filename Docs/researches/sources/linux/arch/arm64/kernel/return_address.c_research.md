# Research: sources/linux/arch/arm64/kernel/return_address.c

## Purpose
- Implements `return_address()` for arm64 by walking the current task’s stack and extracting a caller PC at a requested depth.
- Provides a probe-safe helper used by generic kernel code that wants a best-effort return address.

## Important APIs/Data Structures
- `struct return_address_data`: carries remaining depth and captured address through the stack walker callback.
- `save_return_addr()`: callback for `arch_stack_walk()` that decrements depth until the desired frame is reached.
- `return_address(unsigned int level)`: exported API.

## Control Flow
- `return_address()` seeds `level + 2` to skip its own frame and the direct caller’s helper frame, then walks the current stack.
- `save_return_addr()` stops the walk once the target depth reaches zero and stores the current PC.
- Returns `NULL` if the requested depth was not found.

## Dependencies
- Depends on `arch_stack_walk()` and stack walking conventions for arm64.
- Marked `NOKPROBE_SYMBOL` to keep probe instrumentation from recursing into stack-walk internals.

## Integration Points
- Exported GPL symbol for in-kernel consumers.
- Complements other debug/introspection code such as stacktrace and register-dump facilities.

## Risks
- Stack walking is inherently best-effort and sensitive to unwindability; missing or unusual frames can return `NULL`.
- Probe exclusion is important because instrumentation of this helper would undermine its own stack assumptions.

## Test/Build Signals
- No dedicated self-test here; correctness is observed indirectly via callers that consume `return_address()`.
- Build-time symbol export and `NOKPROBE_SYMBOL` annotations are the main structural cues.

