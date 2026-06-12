# Research: sources/linux/arch/x86/kernel/fpu/xstate.h

## Purpose
Defines the internal XSAVE helper interface used by the x86 FPU subsystem. The header wraps architecture-specific instructions, exposes the copy/restore entry points implemented in `xstate.c`, and centralizes small policy helpers such as group permission reads, PKRU signal-frame updates, and XFD state synchronization.

## Important APIs/Data Structures
- `enum xstate_copy_mode` names the three user-buffer formats the subsystem supports: FP-only, FXSAVE-compatible, and full XSAVE ABI.
- `xstate_init_xcomp_bv()`, `xfeatures_mask_supervisor()`, and `xfeatures_mask_independent()` are inline policy helpers for compacted layout and supervisor feature masks.
- `XSTATE_OP`, `XSTATE_XSAVE`, and `XSTATE_XRESTORE` macro families wrap fault-tolerant XSAVE/XRSTOR inline assembly with alternatives for XSAVEOPT, XSAVEC, XSAVES, and XRSTORS.
- `os_xsave()`, `os_xrstor()`, `os_xrstor_supervisor()`, and `os_xrstor_safe()` are the inlined save/restore front doors used by context-switch code.
- `xfd_set_state()`, `xfd_update_state()`, and `__xfd_enable_feature()` connect fpstate metadata to the per-CPU `IA32_XFD` MSR cache.

## Control Flow
Most logic here is inline and declarative. Callers first derive masks or update signal-frame metadata, then use the macro-backed instruction wrappers to save or restore state with the right CPU alternative selected at build/runtime patching time. On x86-64, the header also keeps the per-CPU XFD cache coherent by comparing the requested fpstate against `xfd_state` before writing the MSR. Signal helpers write xfeature bits and PKRU payloads into user frames before later restore paths in `xstate.c` consume them.

## Dependencies
Depends on architecture FPU headers, CPU feature detection, MSR access helpers, and current-task accessors. It is tightly coupled to `struct fpstate`, `struct xregs_state`, and the global FPU configuration objects populated in `xstate.c`.

## Integration Points
Included by x86 FPU core code that needs to issue XSAVE/XRSTOR safely without open-coding instruction selection. The header is also the small ABI between signal handling, ptrace/KVM callers, and the deeper implementation in `xstate.c`.

## Risks
Because these wrappers sit at the instruction boundary, incorrect masks or stale `xcomp_bv` contents can turn into immediate machine faults. The inlines deliberately hide significant hardware behavior, so misuse elsewhere can appear as opaque XSAVE/XRSTOR breakage rather than a type or API error.

## Test/Build Signals
Build signals are configuration-specific branches for `CONFIG_X86_64` and debug FPU mode compiling cleanly. Runtime signals are successful state save/restore with no exception-table hits, correct PKRU propagation through signal frames, and stable XFD synchronization on CPUs that support dynamic xstate sizing.
