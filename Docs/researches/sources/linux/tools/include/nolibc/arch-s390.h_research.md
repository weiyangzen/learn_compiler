# Research: sources/linux/tools/include/nolibc/arch-s390.h

## Purpose

`arch-s390.h` provides s390/s390x nolibc syscall wrappers, startup code, and a few architecture-specific syscall adapters. It maps generic nolibc operations onto the s390 Linux ABI.

## Important APIs/Data Structures

The file defines `__nolibc_syscall0()` through `__nolibc_syscall6()`, a weak `_start()` entry point, `struct s390_mmap_arg_struct`, `_sys_mmap()`, `_sys_fork()`, and `_sys_vfork()`. It marks `_sys_mmap`, `_sys_fork`, and `_sys_vfork` as architecture-provided overrides.

## Control Flow

Syscalls put the syscall number in register 1, arguments in registers 2 through 7, execute `svc 0`, and return register 2. Startup copies `%r15` stack pointer to `%r2`, allocates a 160-byte frame, clears the backchain, and calls `_start_c`. `_sys_mmap()` packages six mmap arguments into a struct and passes its address through the one-argument old mmap ABI. Fork helpers call `clone` with s390-specific argument placement.

## Dependencies

The header includes `types.h`, Linux UAPI `sched.h`, `signal.h`, and `unistd.h`, plus `compiler.h`, `crt.h`, and `std.h`. It depends on s390 register constraints and syscall numbers such as `__NR_mmap` and `__NR_clone`.

## Integration Points

It integrates s390 with nolibc's common syscall layer and fills gaps where generic wrappers are not sufficient, notably mmap and fork/vfork behavior.

## Risks

The mmap adapter uses the legacy struct-argument ABI and must match kernel expectations exactly. Startup frame allocation and backchain clearing are ABI-sensitive. Fork/vfork clone flag ordering must remain correct for s390.

## Test/Build Signals

Signals include `-m64` header checks, syscall arity tests, mmap tests using the struct adapter, fork/vfork smoke tests, and startup execution confirming `_start_c` receives the original stack pointer.
