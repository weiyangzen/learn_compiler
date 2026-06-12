# Research: sources/linux/tools/testing/selftests/riscv/cfi/shadowstack.c

## Purpose
This file implements RISC-V shadow-stack subtests covering fork inheritance, map_shadow_stack, write protection, /proc/self/mem GUP access, and signal delivery.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `RISCV_SHADOW_STACK_TESTS`, `SHADOW_STACK_ALLOC_SIZE`, `SS_MAGIC_WRITE_VAL`, `zar`, `bar`, `foo`, `zar_child`, `bar_child`, `foo_child`, `shadow_stack_call_tests`, `shadow_stack_fork_test`, `shadow_stack_map_test`, `shadow_stack_protection_test`, `gup_tests`, ...

## Control Flow
execute_shadow_stack_tests sets a kselftest plan and iterates the shadow_stack_tests table; each callback maps or exercises shadow-stack behavior through fork, direct mapping, write faults, /proc/self/mem access, or signal delivery.

## Dependencies
- headers `"../../kselftest.h"`, `<sys/wait.h>`, `<signal.h>`, `<fcntl.h>`, `<asm-generic/unistd.h>`, `<sys/mman.h>`, `"shadowstack.h"`, `"cfi_rv_test.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
