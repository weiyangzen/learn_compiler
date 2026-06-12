# Research: sources/gcc/libstdc++-v3/python/libstdcxx/v6/xmethods.py

## Purpose
Implements GDB xmethods for libstdc++ types so debugger users can evaluate common container and smart-pointer member functions interactively without requiring the inferior to execute code.

## Important APIs/Data Structures
- Helper probes `get_bool_type()`, `get_std_size_type()`, and `is_specialization_of(...)`.
- Base classes `LibStdCxxXMethod`, `ArrayWorkerBase`, `DequeWorkerBase`, `ListWorkerBase`, `VectorWorkerBase`, and `AssociativeContainerWorkerBase`.
- Method matchers and workers for arrays, deque, forward_list, list, vector, associative containers, `unique_ptr`, and `shared_ptr`.
- `register_libstdcxx_xmethods(locus)`: installs every matcher into GDB.

## Control Flow
Each matcher inspects a candidate class type and method name, checks whether it is a recognized specialization, and if enabled returns a worker object that can compute the result directly from the debugged value. `register_libstdcxx_xmethods` registers all matchers with `gdb.xmethod.register_xmethod_matcher`, which makes GDB consult them during method-call resolution.

## Dependencies
Requires `gdb` and `gdb.xmethod`, plus `re` for type-name pattern checks.

## Integration Points
Imported conditionally by `libstdcxx.v6.__init__` only when the host GDB exposes xmethod support. It complements `printers.py`: pretty-printers improve display, xmethods emulate behavior such as `size()`, `empty()`, `front()`, `back()`, `at()`, `operator[]`, `get()`, `use_count()`, and `unique()`.

## Risks
The workers encode assumptions about libstdc++ internal layouts, so debugger-visible behavior can go stale when container internals change. Xmethods are also debugger-feature-dependent; environments lacking `gdb.xmethod` silently lose this functionality.

## Test/Build Signals
The primary signal is whether registration succeeds and GDB can evaluate the supported methods on matching types. Since the file is pure Python support code, packaging and GDB runtime compatibility matter more than traditional compilation tests.
