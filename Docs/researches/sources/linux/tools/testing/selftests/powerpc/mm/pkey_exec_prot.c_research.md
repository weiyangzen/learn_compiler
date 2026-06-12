# Research: sources/linux/tools/testing/selftests/powerpc/mm/pkey_exec_prot.c

## Purpose
Tests execute permissions in the presence of PowerPC memory protection keys.

## Important APIs/Data Structures
Defines instruction constants, `trap_handler()`, `segv_handler()`, `test()`, and `main()`. Uses pkey allocation/protection helpers from `pkeys.h`.

## Control Flow
The test creates executable instruction buffers, assigns protection keys, changes access rights, attempts execution, and uses signal handlers to verify whether execution succeeds or faults as expected.

## Dependencies
Uses stdio/stdlib/string/signal/unistd and `pkeys.h`; runtime depends on pkey kernel and hardware support.

## Integration Points
Extends the generic execute-protection coverage from `exec_prot.c` into the pkey-specific mm path.

## Risks
Protection-key support is optional and may vary by CPU/kernel. Signal-code expectations can change if the kernel reports execute faults through a different path.

## Test/Build Signals
Build signal is `pkey_exec_prot`; runtime pass means pkey execute protections match expected behavior or skip occurs when pkeys are unavailable.
