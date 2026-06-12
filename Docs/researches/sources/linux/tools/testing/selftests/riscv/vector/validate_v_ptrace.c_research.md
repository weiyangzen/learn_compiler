# Research: sources/linux/tools/testing/selftests/riscv/vector/validate_v_ptrace.c

## Purpose
This file exercises RISC-V vector ptrace regset behavior across disabled vector state, early debug, syscall clobbering, invalid CSR values, and valid CSR variants.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `SR_FS_DIRTY`, `CSR_VXRM_SHIFT`, `VECTOR_1_0`, `XTHEAD_VECTOR_0_7`, `vector_test`, `xthead_test`.

## Control Flow
Uses kselftest cases and fixtures to fork/trace children, inspect and mutate NT_RISCV_VECTOR regsets, test syscall and early-debug paths, then sweep invalid and valid CSR fixture variants.

## Dependencies
- headers `<sys/ptrace.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<sys/uio.h>`, `<unistd.h>`, `<errno.h>`, `<linux/ptrace.h>`, `<linux/elf.h>`, `"kselftest_harness.h"`, `"v_helpers.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- kselftest cases/fixtures: `ptrace_v_not_enabled`, `ptrace_v_early_debug`, `ptrace_v_syscall_clobbering`, `v_csr_invalid/ptrace_v_invalid_values`, `v_csr_valid/ptrace_v_valid_values`, `v_csr_invalid`, `v_csr_valid`, `v_csr_invalid/new_vlenb`, `v_csr_invalid/vcsr_invalid_reserved_bits`, `v_csr_invalid/vtype_invalid_reserved_bits`, `v_csr_invalid/invalid_vill_bit`, `v_csr_invalid/reserved_vsew`.
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
