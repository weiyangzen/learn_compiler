# Research: sources/gcc/libvtv/testsuite/libvtv.cc/thunk_vtable_map_attack.cc

## Purpose
This testcase checks that generated `__vtable_map` variables become protected after initialization and cannot be overwritten from user code. It also keeps a thunk-based virtual call in the same program so normal verified dispatch still happens after the protection checks.

## Important APIs/Data Structures
- Important objects are the multiple-inheritance hierarchy `A/B/C/D`, the extern `_ZN4_VTVI...__vtable_mapE` symbols, and the SIGSEGV handler using `sigsetjmp`/`siglongjmp`.
- `use(B*)` contains both protection attacks and the final thunked virtual dispatch.

## Control Flow
`main` first triggers some iostream virtual traffic by reading through `std::istream*`, then installs a `SIGSEGV` handler and calls `use(&c)`.
`use` attempts to write to a local TU's map variable and a libstdc++ map variable; each attempted write is expected to SIGSEGV and bounce back through `siglongjmp`. After both writes fail, it performs a normal `b->access()` call through the `B` base.

## Dependencies
It depends on signals, setjmp, iostreams, compiler-emitted `_VTVI...` map symbols, and the runtime's `mprotect`-based permission model.

## Integration Points
The case ties together two VTV promises: valid thunked dispatch should still work, and the metadata used to decide validity should itself be read-only.

## Risks
- The source opens `./thunk_vtable_map_attack.cpp` even though the file here is `thunk_vtable_map_attack.cc`, which is a concrete runtime-path mismatch.
- Jumping out of a signal handler is technically dubious but deliberate in this stress test.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
