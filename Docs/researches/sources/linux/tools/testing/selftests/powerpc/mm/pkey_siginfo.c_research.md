# Research: sources/linux/tools/testing/selftests/powerpc/mm/pkey_siginfo.c

## Purpose
Validates `siginfo_t` reporting for faults caused by PowerPC protection-key permissions.

## Important APIs/Data Structures
Defines `PROT_RWX`, `NUM_ITERATIONS`, `segv_handler()`, `reset_pkeys()`, `test()`, and `main()`. Uses pkey helpers and threaded fault generation.

## Control Flow
The test configures mappings with pkeys, deliberately violates access rights, catches SIGSEGV, inspects siginfo fields such as the reported pkey, resets permissions, and repeats over many iterations.

## Dependencies
Uses pthreads, mmap/signal/string/unistd, and `pkeys.h`.

## Integration Points
Part of mm pkey coverage alongside `pkey_exec_prot.c`, focusing on diagnostic metadata rather than only permission enforcement.

## Risks
High iteration count can expose races but also increases runtime. Incorrect pkey reset in the handler can cascade failures across iterations or threads.

## Test/Build Signals
Runtime pass means each pkey fault reported the expected siginfo and the test completed the iteration loop without unexpected faults.
