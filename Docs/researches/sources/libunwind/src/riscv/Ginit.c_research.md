# Research: sources/libunwind/src/riscv/Ginit.c

## Purpose
Builds the RISC-V local address-space backend. It maps RISC-V registers into `ucontext`, implements direct local memory/register/fpreg accessors, adds optional memory validation, and initializes the singleton local address space.

## Important APIs/Data Structures
Important APIs are `tdep_uc_addr()`, `riscv_local_addr_space_init()`, `access_mem()`, `access_reg()`, `access_fpreg()`, `get_dyn_info_list_addr()`, `get_static_proc_name()`, and memory-validation helpers such as `tdep_init_mem_validate()` and `validate_mem()`.

## Control Flow
`uc_addr()` treats the saved machine context as an array with slot 0 as PC, slots 1..31 as GPRs, and the following block as FPRs. `access_mem()` optionally validates pages before reading. Scalar and FP accessors route through `uc_addr()`. `riscv_local_addr_space_init()` zeroes the singleton, installs callbacks, sets address size and endianness, and flushes caches.

## Dependencies
Depends on `unwind_i.h`, local `ucontext` layout assumptions, system calls such as `pipe2`/`fcntl`/`msync`/`mincore`, and ELF procedure-name helpers.

## Integration Points
Central integration point for local RISC-V unwinding: init, step, resume, and local symbol lookup all depend on the accessor table created here.

## Risks
Risks include hard-coded `ucontext` layout assumptions, raw local memory dereference, and heuristic page-validation logic that reduces but does not eliminate unsafe reads.

## Test/Build Signals
Build signal is compile-time selection of optional validation features and linkage to helper symbols. Runtime signal is correct local backtracing plus sensible behavior on invalid-memory edge cases.
