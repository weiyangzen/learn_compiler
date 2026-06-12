# Research: sources/linux/arch/s390/include/uapi/asm/ptrace.h

## Purpose
Defines the s390 ptrace ABI: register offsets, PSW bit encodings, floating-point and PER/watchpoint structures, nonstandard ptrace requests, and the `user_regs_struct` layout exposed to debuggers and tracers.

## Important APIs/data structures
The `PT_*` offset constants map userspace tools onto the kernel register image. `psw_t`, `s390_regs`, `s390_fp_regs`, `user_pt_regs`, `per_struct`, `ptrace_area`, `ptprot_area`, and `struct user_regs_struct` are the main data carriers. Request constants such as `PTRACE_PEEKUSR_AREA`, `PTRACE_ENABLE_TE`, `PTRACE_SINGLEBLOCK`, and `PTRACE_PROT` extend generic ptrace for s390 features like transaction execution and PER-based watchpoints.

## Control flow
The header itself is declarative, but it encodes debugger control flow. Tracers read/write register blocks by offset, switch stepping modes with ptrace request numbers, and manipulate `per_struct` to configure branch, instruction-fetch, or storage-alteration monitoring.

## Dependencies
Depends on `linux/const.h`, `linux/types.h`, and `linux/stddef.h`. Semantically it depends on s390 PSW semantics, PER lowcore state, and the kernel ptrace implementation that consumes these layouts.

## Integration points
Used by `gdb`, `strace`, crash tools, seccomp/audit adjacent code, and the in-kernel signal/ptrace paths that copy state to and from userspace. The breakpoint opcode and syscall opcode constants also feed disassembly and trap tooling.

## Risks
This is one of the highest-stability headers in the set. Offset mistakes, bitfield reinterpretation, or struct padding changes would break debuggers immediately. The PER structures are especially sensitive because they reflect hardware tracing state that is easy to misconfigure.

## Test/build signals
Build signal is successful compilation of ptrace consumers and assembly that assumes the same offsets. Runtime signals come from debugger attach/step/watchpoint behavior, signal frame correctness, and ptrace regression tests on real s390 systems.
