# Research: sources/linux/arch/arm64/include/uapi/asm/ptrace.h

## Purpose
- Defines the ARM64 ptrace and regset UAPI, including PSTATE bits, user-visible register structures, SVE or ZA layout helpers, PAC key structures, and GCS state.

## Important APIs/data structures
- Flag and mode macros cover EL values, interrupt masks, PAN, UAO, DIT, TCO, branch type, ptrace extensions, and MTE tag access operations.
- `struct user_pt_regs`, `struct user_fpsimd_state`, `struct user_hwdebug_state`, `struct user_sve_header`, `struct user_pac_*`, `struct user_za_header`, and `struct user_gcs` define exported state blocks.
- Large macro families such as `SVE_PT_*` and `ZA_PT_*` compute offsets and sizes for variable-length SVE and SME register payloads.

## Control flow
- Debuggers and tracing tools inspect or update regsets using these structures and sizing macros; the kernel consumes the same ABI in ptrace and core-dump code.
- The variable-length sections derive sizes from runtime vector length metadata, so consumer code must read headers first and only then interpret payload offsets.

## Dependencies
- Depends on Linux types, ARM64 HWCAP declarations, and low-level SVE sizing helpers from `asm/sve_context.h`.

## Integration points
- This header is the main register ABI contract for ptrace, perf, core dumps, debuggers, and crash analyzers on ARM64.

## Risks
- The dynamic SVE and ZA layout macros are easy to misuse if callers treat them as fixed-size structs.
- Public bit definitions like `PSR_*` and ptrace command numbers are ABI-stable and must stay synchronized with the kernel's actual regset handling.
- New architectural state such as PAC, SME, or GCS expands a shared debugger ABI, so backward-compatibility constraints are severe.

## Test/build signals
- Header consumers include libc, GDB, perf, elfutils, and kernel core-dump code; successful cross-project builds are strong signals.
- Runtime validation comes from ptrace selftests and debugger interoperability more than from a local unit test.
