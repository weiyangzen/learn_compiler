# Research: sources/libunwind/src/ptrace/_UPT_get_dyn_info_list_addr.c

## Purpose
Attempts to locate libunwind’s dynamic-unwind-info list head in a remote process. In this subset the real implementation exists only for Linux IA64; other targets compile a stub.

## Important APIs/Data Structures
Important APIs are internal `get_list_addr(...)` and exported `_UPT_get_dyn_info_list_addr(...)`. Important data is `struct UPT_info` and, on IA64/Linux, the map iterator plus cached ELF state.

## Control Flow
On Linux IA64 it walks remote mappings, maps candidate ELF images, tests whether they contain unwind tables, and then asks `_Uia64_find_dyn_list()` for the dynamic list address, counting how many candidates it finds. On all other targets the helper is a warning stub that reports zero candidates. The wrapper returns success only when a list address is actually found.

## Dependencies
Depends on `_UPT_internal.h`; IA64/Linux builds also depend on `elf64.h`, `os-linux.h`, mapping helpers, and target-dependent unwind-table discovery.

## Integration Points
Used by remote unwinding paths that need dynamically registered unwind tables rather than only static ELF unwind sections.

## Risks
Main risk is explicit incompleteness outside IA64/Linux. Even on IA64 it assumes at most one winning list head and uses an assertion rather than conflict resolution.

## Test/Build Signals
Build signal is obvious because unsupported targets compile the stub and may warn. Runtime signal, where implemented, is successful unwinding across dynamically registered unwind info.
