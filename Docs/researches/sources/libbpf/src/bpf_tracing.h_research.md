# Research: sources/libbpf/src/bpf_tracing.h

Source group: `group-004754-a728809ef301`
Grouped report: `Docs/researches/groups/group-004754-a728809ef301_research.md`

## `sources/libbpf/src/bpf_tracing.h`
Purpose: tracing-oriented convenience header that abstracts architecture-specific `pt_regs` layouts and provides typed wrapper macros for fentry/tp_btf, kprobe/kretprobe, uprobe, and syscall probes.

Important symbols/configuration:
- Target-arch detection:
  - Prefers explicit `__TARGET_ARCH_xxx` defines, otherwise falls back to compiler architecture macros.
  - Sets `bpf_target_*` and `bpf_target_defined`.
- Per-architecture register mapping:
  - Defines `__PT_PARMn_REG`, `__PT_PARMn_SYSCALL_REG`, `__PT_RET_REG`, `__PT_FP_REG`, `__PT_RC_REG`, `__PT_SP_REG`, `__PT_IP_REG`.
  - Handles special user-space-visible register structs on some arches via `__PT_REGS_CAST`.
  - Extra helper structs like `pt_regs___arm64`, `pt_regs___riscv`, `pt_regs___s390` expose syscall-original registers for CO-RE reads.
- Generic access macros:
  - `PT_REGS_PARMn`, `PT_REGS_*_CORE`, `PT_REGS_PARMn_SYSCALL`, `PT_REGS_SYSCALL_REGS`, `BPF_KPROBE_READ_RET_IP`, `BPF_KRETPROBE_READ_RET_IP`.
- Program-definition wrappers:
  - `BPF_PROG` for generic typed `u64[]` trampoline contexts.
  - `BPF_PROG2` extends this to struct/union args that may consume two `u64` slots.
  - `BPF_KPROBE`, `BPF_KRETPROBE`, `BPF_UPROBE`, `BPF_URETPROBE`.
  - `BPF_KSYSCALL`/`BPF_KPROBE_SYSCALL` hide syscall-wrapper vs non-wrapper calling convention differences using `extern _Bool LINUX_HAS_SYSCALL_WRAPPER __kconfig`.

Dependencies:
- Includes `bpf_helpers.h`, so it depends on the helper ABI layer and CO-RE support macros such as `BPF_CORE_READ`.
- Requires architecture-specific kernel/user register structure layouts to match the selected target.
- Uses compiler extensions heavily: statement expressions, variadic macro dispatch, `typeof`, `__builtin_choose_expr`.

Integration role:
- This is the author-facing tracing abstraction in libbpf. It lets one write portable-ish tracing BPF code using named typed arguments instead of raw register extraction.
- It centralizes architecture quirks so user probe code can stay largely architecture-agnostic.
- `BPF_KSYSCALL` is especially important for syscall probes because it hides `CONFIG_ARCH_HAS_SYSCALL_WRAPPER` differences.

Risks:
- Wrong or missing target-arch selection breaks argument decoding completely; the fallback macros intentionally emit compile-time errors through `__BPF_TARGET_MISSING`.
- `BPF_PROG2` exists because struct arguments can span two `u64` slots; using `BPF_PROG` in those cases would misdecode the trampoline context.
- Syscall handling is explicitly incomplete for some historical arch-specific quirks (`mmap`, `clone`, socketcall, compat syscalls).
- The header mixes direct register access and CO-RE reads depending on architecture and wrapper mode; portability depends on matching the real kernel/userspace-exposed register type.
- Many macros suppress `-Wint-conversion`, so type mismatches may compile more easily than they should.

Study notes:
- Read the file in layers: target detection, arch register maps, generic `PT_REGS_*` API, then probe-definition macros.
- `BPF_KPROBE` and `BPF_KSYSCALL` are thin adapters over the same idea: decode raw context into a typed inline helper call.
- `BPF_PROG2` is the key advanced macro; its register-counting and union-casting machinery is what makes typed struct arguments work for trampoline-based tracing.
