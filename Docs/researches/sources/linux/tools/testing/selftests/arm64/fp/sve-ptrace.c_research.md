# Research: sources/linux/tools/testing/selftests/arm64/fp/sve-ptrace.c

## Purpose
Ptrace ABI test for SVE and streaming SVE register sets. It validates vector-length setting, inherit flags, SVE-format and FPSIMD-format register payloads, unsupported feature behavior, and FPSIMD/SVE data conversion through ptrace.

## Important APIs/Data Structures
`struct vec_type` describes SVE versus Streaming SVE: name, auxv source, HWCAP bit, regset note, and prctl setter. Helpers `get_fpsimd()`, `set_fpsimd()`, `get_sve()`, and `set_sve()` wrap `PTRACE_GETREGSET`/`PTRACE_SETREGSET`. It manipulates `struct user_sve_header`, `struct user_fpsimd_state`, `SVE_PT_REGS_*` flags, and vector-length macros.

## Control Flow
The child calls `PTRACE_TRACEME` and stops. The parent waits for the deliberate `SIGSTOP`, then for each vector type checks unsupported read/write behavior, FPSIMD access through SVE regsets, inherit flags, invalid VLs, and every VQ from minimum to `TEST_VQ_MAX`. Supported VLs get full set/read data tests in SVE and FPSIMD formats. A special case covers SVE-format FPSIMD writes on SME-only systems.

## Dependencies
Depends on ptrace, auxv HWCAP/HWCAP2, `asm/sigcontext.h`, `asm/ptrace.h`, and `kselftest.h`. Requires kernel support for the relevant regset notes.

## Integration Points
Exercises the same kernel regset ABI used by debuggers and complements the broader `fp-ptrace.c` state-machine test.

## Risks
Expected test counts are formula-based and can drift if cases are added. VL probing intentionally includes one beyond the architectural maximum used by current hardware. A typo in result comparisons or note sizes can turn a kernel ABI issue into a false test failure.

## Test/Build Signals
`main()` sets `EXPECTED_TESTS`, forks one tracee, runs parent checks, kills the child, and prints kselftest counts. Unsupported features produce explicit skips for their cases.
