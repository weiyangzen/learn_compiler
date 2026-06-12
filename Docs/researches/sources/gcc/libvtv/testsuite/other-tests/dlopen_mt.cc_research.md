# Research: sources/gcc/libvtv/testsuite/other-tests/dlopen_mt.cc

## Purpose
This testcase scales the shared-object attack test to many threads and many shared objects. It checks that repeated `dlopen`/`dlsym`/`dlclose` cycles do not corrupt VTV bookkeeping under concurrency.

## Important APIs/Data Structures
- Important constants are `NUM_REPEATS 10`, `NUM_THREADS 10`, and `NUM_SOS 100`.
- Key interfaces are `do_dlopen`, `do_dlopens`, `pthread_create/join`, and the replacement `__vtv_verify_fail` hook.

## Control Flow
Each thread repeatedly waits for its wave, opens a different shared object, resolves its `so_entry_N` symbol, executes it, closes the handle, and then participates in a CAS-based barrier that advances the global wave.

## Dependencies
It depends on `libdl`, `pthread`, the bank of `soN.so` libraries produced by the shell harness, and VTV's loader integration.

## Integration Points
This is the concurrency-heavy partner to `dlopen.cc`, stressing loader-state interaction rather than just one module's lifetime.

## Risks
- The synchronization model is busy-wait based and assumes deterministic shared object availability and naming.
- Because the override of `__vtv_verify_fail` only increments a counter, some unexpected verification failures could be masked unless the shared-object code checks the counter carefully.

## Test/Build Signals
The signal is that all waves of library open/execute/close cycles finish without deadlock or loader-related aborts.
