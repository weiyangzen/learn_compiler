# Research: sources/linux/tools/lib/bpf/bpf_tracing.h

## Purpose
This header provides architecture-aware tracing convenience macros for BPF programs. It maps `struct pt_regs` register layouts to generic `PT_REGS_*` accessors and supplies typed wrappers for tracing, kprobe, kretprobe, and trampoline-style BPF program entry points.

## Important APIs/Data Structures
- Target detection macros derive `bpf_target_*` from `__TARGET_ARCH_xxx` or compiler architecture defines.
- Per-architecture register macros define parameter, syscall-parameter, return, frame pointer, stack pointer, return-code, and instruction-pointer registers for x86, s390, arm, arm64, mips, powerpc, sparc, riscv, arc, and loongarch.
- Public accessors include `PT_REGS_PARMn`, `PT_REGS_PARMn_CORE`, `PT_REGS_PARMn_SYSCALL`, `PT_REGS_RET`, `PT_REGS_FP`, `PT_REGS_RC`, `PT_REGS_SP`, and `PT_REGS_IP`.
- Program wrapper macros include `BPF_PROG`, `BPF_PROG2`, `BPF_KPROBE`, and `BPF_KRETPROBE`.
- Ret-IP helpers: `BPF_KPROBE_READ_RET_IP` and `BPF_KRETPROBE_READ_RET_IP` with architecture-specific behavior.

## Control Flow
- Preprocessor target selection defines the register names for the compilation target; if no target is found, accessor macros expand to pragmas that force a compile-time diagnostic.
- `PT_REGS_*` macros cast architecture-specific `pt_regs` variants and read direct or CO-RE-relocatable fields.
- `BPF_PROG` and `BPF_PROG2` generate an externally visible BPF entry function plus an inline typed implementation, casting raw `u64` context slots into named arguments.
- Kprobe wrappers read input or return-value registers from `struct pt_regs` before calling the typed implementation.

## Dependencies
- Includes `bpf_helpers.h` and uses `BPF_CORE_READ` from `bpf_core_read.h`-compatible contexts.
- Requires architecture-specific `struct pt_regs` or user register structs from `vmlinux.h`/kernel headers.
- Uses compiler extensions for variadic macros, statement expressions, `typeof`, and `__builtin_choose_expr`.

## Integration Points
- BPF tracing programs include this header to write portable argument access code across architectures.
- Build systems can pass `-D__TARGET_ARCH_xxx` to force the target architecture when compiling for BPF.
- Wrapper macros produce function shapes libbpf recognizes from ELF sections created with `SEC()`.

## Risks
- Wrong or missing target architecture produces incorrect register access or compile-time missing-target diagnostics.
- Some accessors are marked unsupported on architectures/register positions that do not exist; using them fails at compile time.
- Struct argument handling in `BPF_PROG2` depends on trampoline context layout and supports only expected small struct sizes.
- Architecture register conventions are kernel-ABI-sensitive and need updates when new architectures or syscall wrappers change.

## Test/Build Signals
- Compile BPF samples for each supported `__TARGET_ARCH_xxx` and exercise direct and `_CORE` register accessors.
- Runtime tests should validate kprobe/kretprobe argument capture and syscall argument capture on representative architectures.
- Missing target tests should confirm the intentional diagnostic is emitted.
