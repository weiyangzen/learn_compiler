# Research: sources/linux/tools/testing/selftests/x86/test_vsyscall.c

## Purpose
Tests legacy vsyscall page behavior for gettimeofday, time, getcpu, read/execute permissions, emulation, and process_vm_readv access.

## Important APIs/Data Structures
Defines `VSYS` address macros, vDSO syscall wrappers, `init_vdso()`, `init_vsys()`, `test_gtod()`, `test_time()`, `test_getcpu()`, access tests `test_vsys_r()`, `test_vsys_x()`, `test_process_vm_readv()`, `test_emulation()`, handlers, and `main()`.

## Control Flow
The program resolves vDSO fallbacks, calls fixed-address vsyscall functions, compares results with real syscalls/vDSO, probes whether the page is readable/executable, checks process memory reads, and validates emulation faults/traps as appropriate for the configured vsyscall mode.

## Dependencies
Uses fixed x86 vsyscall addresses, dlsym/vDSO lookup, syscalls, signal recovery, `/proc/self/maps`, and process_vm_readv.

## Integration Points
Covers legacy x86 vsyscall ABI compatibility and security mode behavior.

## Risks
Kernel boot configuration may set vsyscall to native/emulate/none; address assumptions are x86-64-specific and signal-based probes are sensitive to handler state.

## Test/Build Signals
Pass requires observed read/execute/emulation behavior to match the detected mode and functional calls to agree with syscall results.
