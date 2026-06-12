# Research: sources/llvm-project/lldb/examples/ptrace_example.c

## Purpose
This Linux AArch64 demo shows basic `ptrace` debugging without LLDB or `lldb-server`. It forks an inferior, lets it trap on a `BRK #0` instruction, patches the breakpoint instruction to NOPs, single-steps, then continues the child to completion.

## Important APIs/Data Structures
The important system APIs are `fork`, `ptrace`, `wait`, `PTRACE_TRACEME`, `PTRACE_GETREGSET`, `PTRACE_POKETEXT`, `PTRACE_SINGLESTEP`, and `PTRACE_CONT`. Register access uses `struct user_pt_regs` with an `iovec` and `NT_PRSTATUS`. The AArch64 replacement instruction word is `0xd503201fd503201f`, representing two NOP instructions packed for a 64-bit `PTRACE_POKETEXT` write.

## Control Flow
`main` forks. The child runs `inferior`, calls `PTRACE_TRACEME`, prints "Before breakpoint", executes inline assembly containing `BRK #0` followed by `nop`, then prints "After breakpoint" once resumed. The parent runs `debugger`, waits for the stop, reads registers to find `regs.pc`, overwrites the breakpoint pair with NOPs, single-steps over the patched instruction, waits again, continues the child, and waits for exit.

## Dependencies
The file is AArch64 Linux-specific. It includes Linux ptrace and ELF headers, expects AArch64 user register definitions, and uses inline AArch64 assembly. It is not portable to x86, macOS, or non-Linux ptrace variants without changes.

## Integration Points
This is a standalone debugging primitive example rather than an LLDB integration. It is useful for kernel experimentation and for isolating ptrace behavior outside the LLDB stack.

## Risks
The code assumes the stop is the intended breakpoint and does not thoroughly distinguish signal causes or child exit states. `PTRACE_POKETEXT` writes eight bytes at the current PC, so the inline assembly deliberately emits two instructions to avoid clobbering nearby code; changing the assembly layout can break that assumption. There is minimal error reporting and no cleanup if the parent exits early.

## Test/Build Signals
On AArch64 Linux, compiling and running the program should print "Before breakpoint" followed by "After breakpoint". Successful execution indicates register read, text patching, single-step, and continue operations all worked.
