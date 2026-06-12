# Research: sources/linux/include/uapi/linux/kcov.h

## Purpose
`kcov.h` defines the UAPI ioctl and data formats for kernel coverage collection. It supports program-counter tracing, comparison tracing, and remote coverage handles for fuzzing and test instrumentation.

## Important APIs/Data Structures
Ioctls include `KCOV_INIT_TRACE`, `KCOV_ENABLE`, `KCOV_DISABLE`, and remote-enable support through `struct kcov_remote_arg`. Modes include trace-PC and trace-CMP. Comparison records use `struct kcov_cmp` with type/const/size metadata and operands. Macros define comparison size and type masks, plus remote handle helpers.

## Control Flow
A fuzzer opens the KCOV device, initializes a shared trace buffer, mmaps it, enables a mode, runs target code, disables collection, and reads coverage records from the buffer. Remote coverage setup supplies handles so work executed outside the current task can be attributed.

## Dependencies
The header includes Linux UAPI integer and ioctl types through the surrounding include environment and declares fixed-size records for mmap-visible data.

## Integration Points
It integrates with kernel fuzzers such as syzkaller, unit/integration tests that collect kernel coverage, and subsystem code instrumented for remote coverage.

## Risks
The trace buffer format depends on mode. Comparison records require correct interpretation of size/type bits, and remote handle misuse can merge unrelated coverage. KCOV is usually debug/testing infrastructure and may be disabled in production kernels.

## Test/Build Signals
Build checks should compile ioctl constants and record structures. Runtime signals include successful trace-buffer mmap, nonzero PC coverage after executing instrumented syscalls, comparison records in CMP mode, and expected errors when KCOV is unavailable.
