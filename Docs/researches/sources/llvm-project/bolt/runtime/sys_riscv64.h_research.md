# Research: sources/llvm-project/bolt/runtime/sys_riscv64.h

## Purpose

`sys_riscv64.h` supplies the RISC-V 64-specific low-level runtime substrate used by BOLT's instrumentation/runtime code when it cannot rely on libc wrappers. It preserves machine state around runtime entry points, computes the load-time delta for BOLT's hot text, and exposes direct syscall helpers for file, memory, process, signal, and timing operations.

## Important APIs/Data Structures

Key macros and helpers in this header are:
- `LLVM_TOOLS_LLVM_BOLT_SYS_RISCV`
- `SAVE_ALL`
- `RESTORE_ALL`
- `getTextBaseAddress`
- `__read`
- `__write`
- `__munmap`
- `__exit`
- `__open`
- `__getdents64`
- `__readlink`
- `__lseek`
- `__ftruncate`
- `__close`
- `__madvise`

The file assumes shared runtime types such as `dirent64`, `timespec`, and `UtsNameTy` are provided by the including runtime headers. `SAVE_ALL` and `RESTORE_ALL` are inline-assembly string macros rather than C functions, because callers splice them into runtime assembly sequences.

## Control Flow

Runtime code includes this header for the selected architecture, emits `SAVE_ALL` before entering instrumentation logic, calls wrappers such as `__read`, `__write`, `__mmap`, or `__open`, then emits `RESTORE_ALL` before returning to the instrumented program. `getTextBaseAddress()` obtains both a runtime PC-relative address and a static relocation-style address for `__hot_end`, subtracts them, and returns the slide used to map sampled runtime PCs back to static BOLT metadata.

Each syscall wrapper loads arguments into the ABI-mandated registers, loads the syscall number, executes `ecall` with a0-a7 register bindings, and returns the kernel result without errno translation. The x86-64 variant gates several syscall numbers for Apple versus Linux and omits Linux-only wrappers behind `!defined(__APPLE__)`; the RISC-V variant uses Linux-style syscall numbers throughout.

## Dependencies

This header depends on compiler support for GNU inline assembly, the target architecture ABI, BOLT runtime symbols such as `__hot_end`, and type definitions from the including runtime support code. It also depends on the host kernel syscall ABI matching the hard-coded numbers and argument registers.

## Integration Points

The functions are consumed by BOLT runtime sources that need allocation, file I/O, directory scanning, process control, signal masking, sleep, protection changes, and runtime finalization without linking against libc. The register-save macros integrate with assembly trampolines that must not corrupt application registers while profiling or instrumenting execution.

## Risks

The main risk is ABI drift or an incorrect syscall number/register assignment, because failures surface as raw negative return values or corrupted runtime state. Missing clobbers in inline assembly could let the compiler reuse registers incorrectly. The text-base calculation depends on `__hot_end` being present and linkable in both dynamic and static forms. Because wrappers do not translate errno or retry interrupted calls, higher-level runtime code must interpret kernel returns directly.

## Test/Build Signals

Build signals are successful compilation of the BOLT runtime for RISC-V 64, including inline assembly constraints and references to `__hot_end`. Runtime signals include successful BOLT instrumentation startup, profile file creation, memory mapping/unmapping, process queries, and clean finalization on RISC-V 64 binaries. Cross-platform x86-64 builds should exercise both Linux and Apple syscall-number paths.
