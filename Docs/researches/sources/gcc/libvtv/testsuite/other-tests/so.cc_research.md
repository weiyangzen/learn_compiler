# Research: sources/gcc/libvtv/testsuite/other-tests/so.cc

## Purpose
This shared-library testcase body is the payload executed via `dlopen`. It creates three polymorphic objects per template instantiation, swaps vptrs to simulate attacks, and relies on the host process's overridden `__vtv_verify_fail` to observe the invalid second call without aborting.

## Important APIs/Data Structures
- Important structures are the templated `base<i>`, `derived<i>`, and `derived2<i>` hierarchies plus the static `bp`, `dp`, and `dbp` instances.
- `exchange_vtptr` is the core attack helper, and `so_entry_<TPID>` is the exported entry point resolved by `dlsym`.

## Control Flow
The entry function first checks normal dispatch, swaps `bp` and `dp` vptrs, verifies that one forged call still executes but with altered semantics, then calls through `dp` and expects the host's failure counter to increase. It finally swaps the vptrs back to restore library state before `dlclose`.

## Dependencies
It depends on `dlfcn`, `vtv_fail.h`, the host-provided `failures` counter and replacement `__vtv_verify_fail`, and template instantiation with `TPID`.

## Integration Points
This file is the shared-object side of the `dlopen.cc` and `dlopen_mt.cc` tests; the shell harness compiles many `soN.so` instances from it.

## Risks
- The comment notes that state restoration is necessary because `dlclose` may not fully reset memory for subsequent reloads in the intended test environment.
- Like the other attack tests, it intentionally performs undefined-behavior vptr writes to probe VTV policy.

## Test/Build Signals
The signal is that the first swapped call survives, the second one triggers the host failure hook, and the library can be reloaded cleanly in later rounds.
