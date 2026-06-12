# Research: sources/linux/tools/testing/selftests/riscv/vector/vstate_ptrace.c

## Purpose
This selftest validates ptrace access to RISC-V vector registers. It confirms that a tracer can read a child's vector register state with `PTRACE_GETREGSET`, modify vector register `v31` with `PTRACE_SETREGSET`, advance the child PC, and let the child observe the updated value.

## Important APIs/Data Structures
`do_ptrace()` wraps `ptrace()` register-set operations with an `iovec`. The vector regset is addressed with `NT_RISCV_VECTOR` and interpreted through `struct __riscv_v_regset_state`, especially its `vlenb` field. General registers are accessed through `NT_PRSTATUS` and `struct user_regs_struct` to increment `pc`. `parent_set_val` and `child_set_val` are random values used to prove the register was changed.

## Control Flow
`main()` sets a two-result kselftest plan, skips if no vector implementation is present, chooses random values, forks, and dispatches child and parent roles. The child enables vector assembly, writes `child_set_val` to `v31`, triggers `ebreak`, then reads `v31` after being resumed and exits according to whether it matches `parent_set_val`. The parent waits for `SIGTRAP`, reads the vector header to learn `vlenb`, reallocates enough storage for all 32 vector registers, checks `v31`, writes the new value, advances `pc` by 4 past `ebreak`, and continues the child.

## Dependencies
The file depends on RISC-V ptrace and ELF note definitions from `<asm/ptrace.h>` and `<linux/elf.h>`, generic ptrace/wait APIs, `kselftest.h`, and `v_helpers.h`. The inline assembly requires a compiler/assembler that accepts `.option arch, +v` and vector instructions.

## Integration Points
It exercises the kernel ptrace regset implementation for the RISC-V vector extension. It also verifies the interaction between vector execution, breakpoint handling, and general-register PC adjustment.

## Risks
The parent calculates the `v31` address from a byte buffer and `vlenb`; incorrect ABI layout assumptions would make the test fragile. The code skips on unsupported vector systems, so build coverage can exist without runtime coverage. Because it advances `pc` by a fixed 4 bytes, the child assembly deliberately disables compressed instruction generation around `ebreak` with `.option norvc`.

## Test/Build Signals
The planned assertions are `GETREGSET vector` and `SETREGSET vector`. Runtime success requires vector support and ptrace regset support. Failures usually appear as missing kselftest results, child nonzero exit, or ptrace operation failure.
