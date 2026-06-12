# Research: sources/gcc/libstdc++-v3/testsuite/backward/strstream_move.cc

## Purpose
- Runtime C++11 regression suite for move construction and move assignment of deprecated `istrstream`, `ostrstream`, and `strstream` types.

## Important APIs/Data Structures
- Ten helper tests cover `std::istrstream`, `std::ostrstream`, `std::strstream`, `str()`, `freeze(false)`, stream state flags, and `pcount()`.
- Uses `VERIFY` to check moved-from states, preserved buffers, and buffer-capacity behavior.

## Control Flow
- `test01`/`test06` validate move construction for input-capable streams.
- `test02`/`test07` validate move assignment after failure states.
- `test03`/`test08` cover heap-backed output buffers, while `test04`/`test09` cover fixed external buffers.
- `test05`/`test10` cover reassignment and `pcount()`/overflow behavior.
- `main` executes all ten scenarios.

## Dependencies
- Depends on `<strstream>` and `<testsuite_hooks.h>` with C++11 runtime support.
- Suppresses deprecation warnings because these classes live in the backward-compatibility layer.

## Integration Points
- Ensures libstdc++ still gives defined move semantics for obsolete stream classes after C++11 introduced move operations.
- Touches both ownership transfer and moved-from observability, which are relevant to legacy code modernized incrementally.

## Risks
- Highly stateful tests can be brittle if implementation details of moved-from backward streams change while still remaining standards-compatible.
- Focus is on selected move scenarios, not every member function after move.

## Test/Build Signals
- `dg-do run { target c++11 }` indicates real runtime execution under C++11.
- Ten `VERIFY`-driven subtests make this one of the denser behavioral backward-compatibility files in the batch.
