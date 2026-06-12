# Research: sources/linux/arch/m68k/kernel/process.h

## Purpose
This header publishes the m68k-specific clone syscall wrapper entry points used by low-level syscall/entry code.

## Important APIs/data structures
It declares `asmlinkage int m68k_clone(struct pt_regs *regs);` and `asmlinkage int m68k_clone3(struct pt_regs *regs);` with only a forward declaration of `struct pt_regs`.

## Control flow
There is no executable control flow here. The header exists so assembly-adjacent code can call into `process.c` using the architecture register-frame calling convention.

## Dependencies
It depends on `<linux/linkage.h>` and the out-of-line definition of `struct pt_regs`.

## Integration points
`process.c` implements both wrappers. Syscall dispatch infrastructure and possibly assembly entry code use these declarations to route clone syscalls through the m68k ABI extraction logic instead of generic wrappers.

## Risks
This is a narrow ABI declaration surface. If the wrappers or `pt_regs` expectations change without updating all consumers, fork/clone entry will fail in a way that is hard to diagnose from C alone.

## Test/build signals
The main signal is clean compilation and successful linkage from syscall dispatch to `process.c`. Runtime validation is ordinary `clone()` and `clone3()` behavior working on m68k.
