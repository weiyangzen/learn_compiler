# Research: sources/linux/include/linux/compiler.h

## Purpose
Provides high-level compiler utility macros used throughout the kernel: branch prediction and profiling, barriers, unreachable annotations, linker retention helpers, intentional data race marking, compile-time type checks, constant-expression detection, and read/write-once integration.

## Important APIs/Data Structures
Important APIs include `likely()`, `unlikely()`, `likely_notrace()`, `unlikely_notrace()`, `barrier()`, `barrier_data()`, `unreachable()`, `KENTRY()`, `RELOC_HIDE()`, `absolute_pointer()`, `OPTIMIZER_HIDE_VAR()`, `__UNIQUE_ID()`, `data_race()`, `__must_be_array()`, `__must_be_byte_array()`, `__must_be_cstr()`, `TYPEOF_UNQUAL()`, `KCFI_REFERENCE()`, `offset_to_ptr()`, `__ADDRESSABLE()`, `__is_constexpr()`, `is_signed_type()`, `is_unsigned_type()`, `statically_true()`, `const_true()`, and `prevent_tail_call_optimization()`. It also references `struct ftrace_likely_data` for branch profiling.

## Control Flow
At compile time, configuration selects plain branch prediction or tracing-aware branch instrumentation. Runtime branch profiling calls `ftrace_likely_update()` when enabled. `data_race()` temporarily disables KCSAN and context analysis around an expression, evaluates it once, then restores instrumentation state.

## Dependencies
The header depends on `compiler_types.h`, ftrace branch data declarations, KCSAN helpers, context-analysis macros, architecture memory barriers, and `asm/rwonce.h`. Several definitions are meaningful only in `__KERNEL__` and non-assembly contexts.

## Integration Points
This is a foundational include for nearly every kernel subsystem. It integrates with ftrace branch profiling sections, linker scripts through `KENTRY` and addressable sections, KCFI type references, object-size/string validation helpers, and architecture read/write-once primitives.

## Risks
Small macro changes have global blast radius. Branch-profiling wrappers must not evaluate arguments more than intended. Barriers and `unreachable()` affect optimizer behavior in low-level code. `data_race()` can hide KCSAN findings if used too broadly.

## Test/Build Signals
Build with branch profiling, profile-all-branches, KCSAN, CFI, objtool, and multiple compilers. Runtime signals include valid branch trace data, no noinstr instrumentation complaints, and no regressions in code using array/string compile-time checks.
