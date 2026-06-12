# Research: sources/gcc/libgo/runtime/runtime.h

## Purpose
This header is the central C-facing contract for libgo runtime code copied or adapted from the gc runtime. It defines primitive integer aliases, forward declarations, imported generated runtime structs, and the broad API surface that C runtime files use to call into Go runtime functionality.

## Important APIs/data structures
- Primitive typedefs: `int8`..`uint64`, `float32/64`, `uintptr`, `intgo`, `uintgo`.
- Core forward-declared runtime types: `G`, `M`, `P`, `String`, `Slice`, `Iface`, `Eface`, `Defer`, `Panic`, `Location`, `Sched`, `_type`, `functype`.
- `struct String` and `struct FuncVal`.
- Inclusion of generated `runtime.inc`, which supplies most runtime layout definitions.
- Declarations for major runtime entrypoints: scheduling, memory allocation, panic, printing, atomics, signal stack handling, notes/locks, netpoll, tracing, context helpers, stack-map probing, and linker symbols.
- Target abstractions like `__go_context_t`, `secondary_stack_pointer`, and `flush_registers_to_secondary_stack`.

## Control flow
As a header it has no executable control flow, but it shapes control everywhere else. C files include it to obtain runtime type layouts and to bind to Go-defined functions using `__asm__(GOSYM_PREFIX "...")`. It also hides platform-specific implementation details behind macros and helper declarations, for example context switching via either custom AMD64/Linux contexts or `ucontext_t`.

## Dependencies
- `config.h`, standard libc/system headers, `array.h`, and generated `runtime.inc`.
- Toolchain-provided builtins for atomics, caller SP/PC, TLS, prefetch, and architecture intrinsics.
- Linker-provided symbols like `__go_end`, `_etext`, `__data_start`, and `_edata`.

## Integration points
- Included by nearly every C file in libgo runtime.
- Bridges C helper files to Go-defined runtime functions and data symbols.
- Encodes ABI between compiler-generated code, hand-written runtime C, and generated system metadata in `runtime.inc`.

## Risks
- This header is ABI-critical: even small layout or prototype mismatches can corrupt scheduler, GC, reflection, or panic handling.
- Generated content from `runtime.inc` means the header’s correctness depends on the sysinfo/mksysinfo pipeline.
- The large number of platform conditionals increases maintenance burden and hidden target-specific behavior.

## Test/build signals
- Its content is shaped by configure results, generated headers, and target macros.
- Many exported declarations have symbol aliases into Go object code, demonstrating cross-language linkage as its primary role.
- Validation is indirect and pervasive: if this header drifts, many runtime subsystems fail to compile or crash early.
