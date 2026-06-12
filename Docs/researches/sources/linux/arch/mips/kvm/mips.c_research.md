# Research: sources/linux/arch/mips/kvm/mips.c

## Purpose
This is the top-level control plane for KVM/MIPS. It ties together VM lifecycle, VCPU creation and run loops, guest exit dispatch, register ioctls, FPU/MSA ownership, stats exposure, tracepoint registration, and module initialization.

## Important APIs/Data Structures
- Global KVM stats descriptors `kvm_vm_stats_desc/header` and `kvm_vcpu_stats_desc/header` define architecture-specific counters.
- `kvm_arch_init_vm()`, `kvm_arch_destroy_vm()`, `kvm_arch_vcpu_create()`, `kvm_arch_vcpu_destroy()`, and `kvm_arch_vcpu_ioctl_run()` implement the primary VM/VCPU lifecycle.
- `__kvm_mips_handle_exit()` is the central exception dispatcher, keyed by host `Cause.ExcCode`.
- Register interfaces are implemented by `kvm_mips_num_regs()`, `kvm_mips_copy_reg_indices()`, `kvm_mips_get_reg()`, and `kvm_mips_set_reg()`.
- FPU/MSA lifecycle is handled by `kvm_own_fpu()`, `kvm_own_msa()`, `kvm_drop_fpu()`, and `kvm_lose_fpu()`.
- The file owns priority-to-IRQ tables, the guest-mode-change trace registration hooks, and the die notifier that masks harmless CSR-restore exceptions.

## Control Flow
- VM creation validates the requested MIPS VM type, allocates the GPA page-table root, and optionally initializes the Loongson IPI device model.
- VCPU creation delegates architecture-specific initialization to callbacks, sets up the compare/count hrtimer, allocates and populates a guest exception/EBase page by calling the dynamic builders in `entry.c`, flushes icache, and then runs callback-driven VCPU setup.
- `kvm_arch_vcpu_ioctl_run()` performs the host-side run loop: load VCPU state, complete deferred MMIO loads if needed, enter guest timing, mark `vcpu->mode = IN_GUEST_MODE`, call into the callback-provided `vcpu_run()`, then unwind timing and signal state on exit.
- `__kvm_mips_handle_exit()` sets default `kvm_run` state, enables local IRQs for host-side handling, traces the exit, dispatches on exception code to callback handlers or emulation paths, redelivers pending interrupts on guest resume, checks pending host signals, and restores FCSR/MSACSR before reentering the guest when appropriate.
- The ioctl surface supports one-reg access, register-list enumeration, capability enabling (`KVM_CAP_MIPS_FPU`, `KVM_CAP_MIPS_MSA`), legacy whole-register get/set, and interrupt injection.
- Module init validates unsupported MMID hardware, performs entry/emulation setup, switches IRQ priority tables on Loongson64, registers the CSR die notifier, and finally registers with the generic KVM core via `kvm_init()`.

## Dependencies
- Depends on nearly every other listed KVM/MIPS file: `entry.c` for generated handlers, `emulate.c` for instruction/timer emulation, `interrupt.c/h` for pending-exception delivery, `stats.c` for debug counters, `fpu.S` and `msa.S` for context save/restore, `mmu.c` for GPA page tables, and `trace.h` for observability.
- Uses a large callback table `kvm_mips_callbacks` to abstract VZ- or CPU-specific operations such as `vcpu_run`, MMU miss handling, timer interrupt queueing, and virtualization enable/disable.
- Integrates with generic KVM infrastructure, hrtimers, signals, SRCU/locking conventions, and Linux module registration.

## Integration Points
- Exposes the architecture implementation to generic KVM through the `kvm_arch_*` hook set.
- Connects userspace-visible ioctls and `struct kvm_run` semantics to the architecture backend.
- Produces tracepoints and stats that are consumed by tracing and KVM statistics tooling.
- Owns platform-specific IRQ mapping, which must align with interrupt priority constants and Loongson IPI injection.

## Risks
- This file is a concentration point for architecture policy and therefore a high regression risk: changes can affect VM creation, guest execution, exits, ioctls, and auxiliary state management all at once.
- Exit dispatch depends on callback correctness. Many cases simply forward to `kvm_mips_callbacks`, so subtle backend bugs surface here as misclassified exits or broken reentry.
- The FPU/MSA ownership logic is careful about FR/FRE/MSAEN interactions and live auxiliary state; getting this wrong leads to silent state corruption or reserved-instruction faults.
- The die-notifier logic depends on exact instruction offsets in `fpu.S` and `msa.S`, creating a brittle but intentional cross-file contract.
- Several architecture hooks are stubbed with `-ENOIOCTLCMD` or no-op behavior, which is safe but means functionality gaps are explicit.

## Test/Build Signals
- Module init/exit (`module_init(kvm_mips_init)`, `module_exit(kvm_mips_exit)`) and `EXPORT_TRACEPOINT_SYMBOL(kvm_exit)` are strong build/linkage signals.
- VCPU stats counters, tracepoints (`kvm_enter`, `kvm_exit`, `kvm_reenter`, `kvm_out`, `kvm_aux`, etc.), and debug register dumps provide rich runtime observability.
- Successful VCPU creation requires the generated exception handlers and callback setup to work end to end, making guest launch itself a broad integration test.
