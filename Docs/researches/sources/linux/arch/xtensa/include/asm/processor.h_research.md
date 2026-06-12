# Research: sources/linux/arch/xtensa/include/asm/processor.h

## Purpose
- Defines core CPU and task-level execution model details for Xtensa: user-space limits, ABI-specific return-address handling, exception constants, and `thread_struct` layout.

## Important APIs/Data Structures
- `TASK_SIZE`, `STACK_TOP`, `EXCCAUSE_MAPPED_NMI`, `EXCCAUSE_MAPPED_DEBUG`, `VALID_DOUBLE_EXCEPTION_ADDRESS`, and interrupt-level helper macros.
- ABI helpers `MAKE_RA_FOR_CALL()`, `MAKE_PC_FROM_RA()`, and spill-slot macros used by low-level stack and clone code.
- `struct thread_struct`, `INIT_THREAD`, `USER_PS_VALUE`, `start_thread()`, `__get_wchan()`, and `init_arch()` declaration.

## Control Flow
- Compile-time ABI selection changes return-address encoding, kernel PS setup, and how new user threads are initialized.
- `start_thread()` preserves syscall state, clears most register state, seeds the user PS bits, and reinitializes windowing state for execve paths.

## Dependencies
- Depends on Xtensa core register definitions from `asm/core.h`, `asm/regs.h`, and trap/register structures from `asm/ptrace.h`.
- Pulls in boot-parameter and type support needed by early arch init and task layout code.

## Integration Points
- Consumed heavily by `entry.S`, `process.c`, signal setup, ptrace register decoding, and stack unwinding.
- Its `thread_struct` layout is mirrored into assembly offsets via `asm-offsets.c`.

## Risks
- Task-size, PS-bit, and ABI helper mistakes propagate into every fork, exec, ptrace, and exception-return path.
- The encoded-return-address helpers must stay in sync with the windowed and call0 ABIs or backtraces and context switches break subtly.

## Test/Build Signals
- Build signal is successful assembly-offset generation and consistent use of `thread_struct` fields by C and assembly.
- Runtime signals are correct thread startup, call-chain recovery, and exception classification for mapped debug or fake NMI cases.
