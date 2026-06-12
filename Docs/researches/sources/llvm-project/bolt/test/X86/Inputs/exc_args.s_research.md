# Research: sources/llvm-project/bolt/test/X86/Inputs/exc_args.s

## Purpose
This assembly fixture models a C++ exception-heavy binary for BOLT X86 tests. It stresses exception table parsing, landing pad discovery, type filter handling, and rewriting code that mixes normal calls, throw paths, catch paths, and cold exception-handling blocks.

## Important APIs/Data Structures
The visible callable symbols are `_Z3fooiiiiiiii`, `_Z11filter_onlyi`, `_Z12never_throwsv`, and `main`. Runtime APIs include `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_begin_catch`, `__cxa_end_catch`, `__cxa_call_unexpected`, `_Unwind_Resume`, `puts`, `printf`, and `abort`. The key data structures are `.gcc_except_table` LSDA records, `.cfi_*` unwind directives, typeinfo objects for `ExcA` through `ExcG`, and string constants used on catch paths.

## Control Flow
`_Z3fooiiiiiiii` stores seven integer arguments, then always throws either `ExcG` or `ExcC` depending on the first argument. `_Z11filter_onlyi` calls `foo` with register and stack arguments, then routes exceptions through a filter landing pad that may resume unwinding or call unexpected. `_Z12never_throwsv` calls `puts` but still carries exception metadata and an unexpected path. `main` loops up to one million iterations, conditionally calls the helper functions, catches a generic exception from `filter_only`, catches `ExcC` from `foo`, validates local bytes, and resumes on unmatched exceptions.

## Dependencies
The file depends on the Itanium C++ ABI exception runtime, libgcc unwinder personality `__gxx_personality_v0`, libc printing and abort routines, and x86-64 System V calling conventions. It also depends on assembler support for `.cfi_escape`, `.gcc_except_table`, weak COMDAT typeinfo sections, and LSDA encodings.

## Integration Points
BOLT integrates this input through function discovery, EH frame and LSDA decoding, relocation of typeinfo references, cold block outlining, and preservation of unwind ranges after layout changes. The stack-passed sixth and seventh extra arguments in calls to `_Z3fooiiiiiiii` exercise call-site boundaries around pushed arguments.

## Risks
Rewriting can corrupt exception dispatch if landing pad offsets, action tables, type filter indexes, or CFI state transitions are miscomputed. Cold outlining may incorrectly move blocks still referenced by LSDA records. A risk specific to this fixture is that `_Z12never_throwsv` looks ordinary but still has EH metadata, so optimizations that infer no exceptional exits must preserve the table semantics.

## Test/Build Signals
Useful signals are successful assembly/linking with C++ runtime symbols, BOLT acceptance of the `.gcc_except_table` records, preserved typeinfo references after rewriting, and runtime behavior that still catches `ExcC` and generic exceptions as encoded.
