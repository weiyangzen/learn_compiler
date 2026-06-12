# Research: sources/linux/tools/testing/selftests/x86/test_syscall_vdso.c

## Purpose
Tests syscall/vDSO entry register preservation and behavior across int80, syscall, and vDSO-assisted paths.

## Important APIs/Data Structures
Defines register snapshot structures, assembly entry `int80`, helpers `get_syscall()`, `print_regs64()`, `check_regs64()`, `prep_args()`, `print_flags()`, `run_syscall()`, `run_syscall_twice()`, `ptrace_me()`, and `main()`.

## Control Flow
The test locates syscall entry points, prepares known register values, invokes syscalls through different mechanisms, captures resulting registers/flags, and compares preserved or clobbered state against x86 ABI expectations. Some runs occur under ptrace to observe traced behavior.

## Dependencies
Uses GNU assembly, signal/select/time headers, ptrace, vDSO symbol lookup assumptions, and x86 syscall ABI details.

## Integration Points
Covers the contract between userspace syscall stubs, vDSO helpers, and kernel entry/exit register handling.

## Risks
Register preservation expectations differ between int80 and syscall paths; compiler register allocation and vDSO availability can alter test coverage.

## Test/Build Signals
Passing output means all checked registers and flags match expected masks for each entry path; build requires x86 assembly support.
