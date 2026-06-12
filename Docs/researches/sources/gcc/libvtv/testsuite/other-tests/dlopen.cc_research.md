# Research: sources/gcc/libvtv/testsuite/other-tests/dlopen.cc

## Purpose
This testcase verifies that VTV state works across `dlopen`/`dlsym`/`dlclose` for a shared object that intentionally performs a valid attack followed by an invalid one. The process overrides `__vtv_verify_fail` locally so the invalid case increments a counter instead of aborting.

## Important APIs/Data Structures
- Important interfaces are `dlopen`, `dlsym`, `dlclose`, and the replacement `__vtv_verify_fail`.
- The global `failures` counter is the observable success metric.

## Control Flow
`main` loads `so0.so`, resolves `so_entry_0`, executes it, and closes the handle. Inside the shared object, one swapped-vptr call is expected to be accepted and a second one is expected to trigger the overridden failure hook.

## Dependencies
It depends on the shared object built from `so.cc`, `libdl`, and ELF symbol interposition of `__vtv_verify_fail`.

## Integration Points
This is the single-threaded loader/regression entry point for the `so.cc` shared-library testcase shape.

## Risks
- The file assumes the shared objects are already built in the working directory chosen by the shell harness.

## Test/Build Signals
The signal is successful load, symbol resolution, execution, and close of the test shared object without process abort.
