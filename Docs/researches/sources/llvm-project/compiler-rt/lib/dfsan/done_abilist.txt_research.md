# Research: sources/llvm-project/compiler-rt/lib/dfsan/done_abilist.txt

## Purpose
`done_abilist.txt` is the DFSan ABI list that classifies runtime, libc, pthread, libffi/libgo, and sanitizer-coverage symbols. It tells the DFSan instrumentation pass whether each function is uninstrumented, discard, functional, or custom.

## Important APIs/Data Structures
- Entries use `fun:<name>=<category>` syntax.
- DFSan interface functions are marked mostly `uninstrumented` and `discard`, with selected custom APIs such as `dfsan_get_label`, `dfsan_get_origin`, and `dfsan_set_write_callback`.
- Allocator functions are generally `discard` because low-level interceptors handle their effects.
- Many math/ctype functions are `functional`, allowing label propagation from inputs to return values.
- Custom groups include memory/string transfer, comparisons, IO output clearing, callbacks, signal handling, pthread creation/join, formatting/scanning, and fork.
- Wildcards cover DFSan wrapper symbols and sanitizer coverage trace symbols.

## Control Flow
The file is data consumed by the compiler instrumentation pipeline and wrapper consistency tooling. During instrumentation, calls matching custom entries are rewritten to `__dfsw_*` or `__dfso_*` wrappers. Discard entries produce untainted outputs, functional entries propagate taint according to simple data dependency rules, and uninstrumented entries avoid recursive instrumentation of runtime/helper functions.

## Dependencies
- Must correspond to wrapper implementations in `dfsan_custom.cpp` and low-level interceptors in `dfsan_interceptors.cpp`.
- Relies on compiler DFSan abilist parsing rules.
- Comments document categories but are not executable.

## Integration Points
- `dfsan_custom.cpp` explicitly states it defines the custom functions listed here.
- The build or test scripts, including DFSan custom-wrapper checks, can compare custom entries against available wrappers.
- Application instrumentation depends on this file to avoid instrumenting DFSan runtime functions and sanitizer coverage callbacks.

## Risks
- Typos affect behavior; one entry uses `disacrd` for `pthread_attr_getstackaddr`, which looks like a misspelling and may not be recognized.
- A custom entry without a matching wrapper will cause link failures or missing taint semantics.
- A discard entry for a function that writes input-derived data can under-taint; an overly broad functional/custom entry can over-taint.
- Glibc version drift can add functions that need new entries or wrappers.

## Test/Build Signals
- DFSan ABI-list parser tests and custom wrapper consistency checks should validate categories and wrapper availability.
- Integration tests around libc calls reveal incorrect classifications through missing taint, excess taint, or link errors.
- Sanitizer coverage and libFuzzer builds rely on the coverage entries and weak wrapper defaults.
