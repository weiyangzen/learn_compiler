# Research: sources/gcc/libstdc++-v3/testsuite/ext/pool_allocator/check_new.cc

## Purpose
This libstdc++ testsuite case exercises a specific `__gnu_cxx::__pool_alloc` behavior in `check_new.cc`.

## Important APIs/Data Structures
- `__gnu_cxx::__pool_alloc<unsigned int>`
- `global `operator new`/`operator delete` overrides`

## Control Flow
The file overrides global allocation operators to inject a controlled failure mode, then toggles a flag so only the target path sees the altered behavior.

## Dependencies
- `cstdlib`
- `ext/pool_allocator.h`
- `replacement_memory_operators.h`

## Integration Points
These files integrate with the libstdc++ extension allocator testsuite as focused checks on `__gnu_cxx::__pool_alloc` semantics. They rely on test hooks rather than container-level adapters, so failures usually point directly at allocator policy, alignment, or exception-handling behavior.

## Risks
Most cases are narrow probes of a historical bug or API edge. They do not measure fragmentation, long-run reuse behavior, multithreaded safety, or performance.

## Test/Build Signals
Runtime files use `VERIFY` or simply succeed by not throwing unexpectedly. Build directives such as alignment options or C++11 requirements signal environment prerequisites. DejaGNU directives present include: { dg-xfail-run-if "AIX operator new" { powerpc-ibm-aix* } }.
