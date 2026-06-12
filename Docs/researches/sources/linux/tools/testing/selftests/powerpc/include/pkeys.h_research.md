# Research: sources/linux/tools/testing/selftests/powerpc/include/pkeys.h

## Purpose
Provides PowerPC protection-key test helpers, syscall wrappers, AMR rights manipulation, and signal decoding utilities.

## Important APIs/Data Structures
Defines protection-right constants, pkey syscall numbers, AMR bit math, `pkey_set_rights`, `sys_pkey_mprotect`, `sys_pkey_alloc`, `sys_pkey_free`, `pkeys_unsupported`, `siginfo_pkey`, `pkey_rights`, and `next_pkey_rights`.

## Control Flow
Helpers update AMR rights, invoke raw pkey syscalls, detect unsupported systems, extract pkey from `siginfo_t`, and iterate rights combinations.

## Dependencies
Depends on `reg.h`, `utils.h`, `mman.h`, raw syscall ABI, and PowerPC AMR/pkey support.

## Integration Points
Included by PowerPC memory-protection-key selftests outside this specific work item but part of the shared include contract.

## Risks
Hard-coded syscall numbers and signal offsets are ABI-sensitive. Unsupported hardware must be detected cleanly to avoid false failures.

## Test/Build Signals
Consumers build when pkey constants and wrappers compile; runtime pkey tests validate allocation, rights, and SIGSEGV metadata.
