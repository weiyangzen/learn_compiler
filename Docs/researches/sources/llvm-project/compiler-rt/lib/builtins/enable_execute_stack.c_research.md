# Research: sources/llvm-project/compiler-rt/lib/builtins/enable_execute_stack.c

## Purpose
Implements `__enable_execute_stack`, used by trampoline-based code to mark stack memory executable when a target ABI requires it.

## Important APIs/Data Structures
Exports `__enable_execute_stack`. Platform code computes a page containing the trampoline and calls `mprotect` on POSIX or uses Windows memory-protection APIs where supported.

## Control Flow
The function rounds the trampoline address down to a page boundary, chooses a trampoline/page size, and applies executable permissions to that memory region. Some platforms compile to a no-op when executable-stack handling is not needed or unsupported.

## Dependencies
Depends on `int_lib.h`, `sys/mman.h`, optional `config.h`, Windows headers, and `unistd.h` for page size discovery.

## Integration Points
Used by nested-function trampolines and other generated-code mechanisms that place instructions on the stack.

## Risks
Security policy and W^X restrictions can make the operation fail or undesirable. Page-size mistakes can modify too little memory or broader memory than intended.

## Test/Build Signals
Build across POSIX/Windows/no-op branches. Runtime tests should create a trampoline, call the helper, and execute it on platforms enforcing non-executable stacks.
