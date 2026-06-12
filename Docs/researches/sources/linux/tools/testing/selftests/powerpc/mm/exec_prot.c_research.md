# Research: sources/linux/tools/testing/selftests/powerpc/mm/exec_prot.c

## Purpose
Tests executable memory protection behavior for mappings with and without execute permission on PowerPC.

## Important APIs/Data Structures
Defines instruction constants `PPC_INST_NOP`, `PPC_INST_TRAP`, `PPC_INST_BLR`, handlers `trap_handler()` and `segv_handler()`, plus `check_exec_fault()`, `test()`, and `main()`.

## Control Flow
The test creates mappings, writes small PowerPC instruction sequences, toggles protections with `mprotect`, attempts execution, and uses SIGTRAP/SIGSEGV handlers to classify expected traps versus execute faults.

## Dependencies
Uses mmap/mprotect/signal libc APIs and `pkeys.h`, which supplies protection-key abstractions even for non-pkey execute checks.

## Integration Points
Part of the mm selftests and shares concepts with `pkey_exec_prot.c` for execute-permission validation.

## Risks
Instruction cache coherency, W^X policy, and architecture-specific execute permissions can affect results. Signal handlers must correctly advance or recover from faulting instructions.

## Test/Build Signals
A passing `exec_prot` binary shows expected execute permissions are enforced and executable mappings run the injected instruction sequence correctly.
