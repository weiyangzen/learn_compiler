# Research: sources/gcc/libgo/runtime/go-caller.c

## Purpose
This file implements the symbol/file/line lookup side of `runtime.Caller` and related runtime PC inspection functions using libbacktrace.

## Important APIs/Data Structures
Important items include `struct caller`, `__go_get_backtrace_state`, `__go_file_line`, `__go_symbol_value`, `Caller`, `runtime_funcfileline`, and `runtime_funcentry`. It also uses a lazily initialized `backtrace_state` guarded by `back_state_lock`.

## Control Flow
The code lazily constructs a libbacktrace state by inspecting `argv[0]`, rejecting suspicious small Docker-style stubs, then reuses that state for symbol lookups. `callback` collects possibly inlined frame data, `__go_file_line` fills Go-visible return structs from `backtrace_pcinfo`/`backtrace_syminfo`, and `Caller` first captures raw locations through `runtime_callers` before packaging the first usable frame.

## Dependencies
It depends on libbacktrace, runtime helpers like `runtime_gostringnocopy`, `runtime_skipInCallback`, `runtime_xadd`, and OS file/stat APIs. It also expects the program argument vector to have been captured earlier by runtime startup.

## Integration Points
This file integrates tightly with `go-callers.c`, which supplies stack walking and skip rules, and with public Go runtime APIs that expose caller metadata to packages like `runtime`, `testing`, and logging frameworks.

## Risks
Stack inspection is sensitive to missing debug info, inlining, container argv quirks, and reentrancy from signal contexts. The comments explicitly admit reliance on libbacktrace string lifetimes and heuristic executable detection, both of which are maintenance risks.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
