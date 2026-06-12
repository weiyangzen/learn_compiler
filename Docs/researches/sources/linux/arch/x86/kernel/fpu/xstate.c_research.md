# Research: sources/linux/arch/x86/kernel/fpu/xstate.c

## Purpose
Owns the x86 XSAVE/XRSTOR policy for Linux tasks, signals, ptrace, KVM guest state, and coredumps. It discovers which xstate components exist, validates their layout and size, initializes boot-time FPU state, translates between kernel storage and user ABI buffers, and manages opt-in growth for dynamic features such as AMX via XFD.

## Important APIs/Data Structures
- `cpu_has_xfeatures()`, `xfeature_size()`, `get_xsave_addr()`, and `get_xsave_addr_user()` are the main query helpers for feature availability and component locations.
- Global caches `xstate_offsets[]`, `xstate_sizes[]`, `xstate_flags[]`, and `xfeature_uncompact_order[]` encode the hardware-discovered XSAVE layout.
- `fpu__init_system_xstate()` and `fpu__init_cpu_xstate()` build the system-wide and per-CPU XSAVE configuration, including `XCR0`, `IA32_XSS`, and initial `XFD` state.
- `__copy_xstate_to_uabi_buf()`, `copy_uabi_from_kernel_to_xstate()`, and `copy_sigframe_from_user_to_xstate()` convert between compacted kernel buffers and the fixed user ABI layout.
- `fpstate_realloc()`, `xstate_request_perm()`, `__xfd_enable_feature()`, and `fpu_xstate_prctl()` implement late allocation and permission gating for dynamic user or guest features.

## Control Flow
Boot starts by enumerating CPUID leaf `0xD`, filtering unsupported or conflicting features, computing default masks, enabling compacted mode when available, and populating size/offset caches. `setup_init_fpu_buf()` then fabricates the canonical init state used as the zero baseline for later copies. Runtime paths split into three groups: state lookup (`get_xsave_addr*()`), ABI translation for signals/ptrace/KVM (`copy_*xstate*()`), and dynamic expansion (`ARCH_REQ_XCOMP_*` and XFD fault handling) which validate permissions, compute new kernel and user buffer sizes, reallocate `struct fpstate`, and update per-task metadata. Auxiliary paths expose AVX-512 status via `/proc`, emit xstate layout notes into coredumps, and provide `xsaves()`/`xrstors()` helpers for independent supervisor components.

## Dependencies
Depends on generic kernel FPU state containers, CPUID/MSR helpers, XSAVE instruction wrappers from `xstate.h`, signal-frame sizing logic, membuf helpers, KVM-facing FPU structures, and coredump/procfs infrastructure. It also relies on architecture feature masks defined in `<asm/fpu/xstate.h>` and on other FPU-local files such as `context.h`, `internal.h`, and `legacy.h`.

## Integration Points
This file is the contract between raw x86 XSAVE hardware and higher layers such as signal delivery, ptrace regset access, KVM guest state management, and task FPU context switching. The exported helpers are consumed by KVM and generic x86 FPU code, while the prctl interface lets user space request facilities that enlarge signal frames and task fpstate storage.

## Risks
The code is highly sensitive to hardware enumeration correctness and struct layout drift: wrong offsets, sizes, or compacted-layout assumptions can corrupt task state or fault during XRSTOR. Dynamic-feature enablement has cross-cutting consequences for signal-stack sizing and guest state lifetime, so locking and permission sequencing bugs would be hard to diagnose.

## Test/Build Signals
Build signals are the numerous `BUILD_BUG_ON()` and runtime sanity checks that compare CPUID-reported sizes against kernel structs. Runtime signals include `x86/fpu:` boot logs, WARN paths for invalid XSAVE layouts, successful ptrace/signal restore of extended state, and correct handling of XFD-triggered first use for dynamic features.
