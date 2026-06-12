# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64.c

## Purpose
Implements AArch64 runtime CPU feature state for compiler-rt, covering out-of-line LSE atomics detection and function multiversioning feature storage.

## Important APIs/Data Structures
Defines hidden globals `__aarch64_have_lse_atomics` and, when FMV is enabled, `__aarch64_cpu_features`. It also provides a local fallback definition of `__ifunc_arg_t` when `<sys/ifunc.h>` is unavailable.

## Control Flow
The file selects OS-specific include fragments by preprocessor target: FreeBSD/OpenBSD, Fuchsia, Android, Linux, Windows, baremetal, Apple, or unimplemented fallback. Those fragments install constructors or init routines that populate the hidden globals from auxv, sysctl, Windows processor features, or platform APIs.

## Dependencies
Depends on `aarch64.h`, `aarch64/hwcap.inc`, and the listed `fmv` and `lse_atomics` include fragments. Host system headers are included only on matching platform branches.

## Integration Points
Integrated with AArch64 builtins, atomic libraries, and compiler-generated FMV resolvers that read `__aarch64_cpu_features` or `__aarch64_have_lse_atomics`.

## Risks
The include order is semantically important and explicitly protected from clang-format reordering. Platform macro mistakes can select a fallback path that silently leaves features disabled.

## Test/Build Signals
Build signals are target gating for AArch64-only compilation and successful platform-specific includes. Runtime tests should verify LSE and FMV bits on each supported OS path.
