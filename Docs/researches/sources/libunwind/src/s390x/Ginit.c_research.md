# Research: sources/libunwind/src/s390x/Ginit.c

## Purpose
Builds the S390X local address-space backend. It maps S390X registers into `ucontext`, implements local memory/register/fpreg accessors, adds optional page validation, and initializes the singleton local address space.

## Important APIs/Data Structures
Important APIs are `tdep_uc_addr()`, `s390x_local_addr_space_init()`, `access_mem()`, `access_reg()`, `access_fpreg()`, `get_dyn_info_list_addr()`, `get_static_proc_name()`, and memory-validation helpers such as `tdep_init_mem_validate()` and `validate_mem()`.

## Control Flow
`uc_addr()` maps GPRs, FPRs, and the instruction pointer (`psw.addr`) into a live `ucontext_t`. `access_mem()` optionally validates pages with a small cache plus `mincore()` or `msync()` probing before dereferencing. Register accessors read/write through those addresses. `s390x_local_addr_space_init()` zeroes the singleton, installs callbacks, flushes caches, and resets the validation cache.

## Dependencies
Depends on `libunwind_i.h`, `config.h`, Linux syscalls/memory APIs, `unwind_i.h`, and local ELF helper symbols.

## Integration Points
Central integration point for local S390X unwinding: local init, stepping, resume, and symbol lookup all depend on the accessor table created here.

## Risks
Risks include OS-layout dependency, raw local memory dereference, and heuristic validation that reduces but does not eliminate unsafe reads. The file also assumes Linux-flavored host services such as `pipe2()` and `SYS_write`.

## Test/Build Signals
Build signal is compile-time selection of optional validation features and syscall helpers. Runtime signal is correct local S390X backtracing plus sensible behavior on invalid-memory edges.
