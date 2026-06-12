# Research: sources/linux/arch/mips/kvm/emulate.c

## Purpose
This file implements instruction and exception emulation for KVM/MIPS, with heavy focus on CP0 Count/Compare virtualization, WAIT handling, branch-delay PC recovery, and MMIO load/store emulation. It is the software execution engine used when guest instructions cannot run directly in hardware.

## Important APIs/Data Structures
- `kvm_compute_return_epc()` and `update_pc()` compute the next guest PC, including branch-delay-slot behavior.
- `kvm_get_badinstr()` and `kvm_get_badinstrp()` retrieve faulting instruction encodings from saved host CP0 state.
- The Count/Compare virtualization layer uses `vcpu->arch.count_hz`, `count_period`, `count_bias`, `count_dyn_bias`, `count_ctl`, `count_resume`, and the `comparecount_timer` hrtimer.
- Timer APIs include `kvm_mips_read_count()`, `kvm_mips_write_count()`, `kvm_mips_write_compare()`, `kvm_mips_set_count_hz()`, `kvm_mips_set_count_ctl()`, `kvm_mips_set_count_resume()`, `kvm_mips_freeze_hrtimer()`, and `kvm_mips_restore_hrtimer()`.
- MMIO paths are `kvm_mips_emulate_store()`, `kvm_mips_emulate_load()`, and `kvm_mips_complete_mmio_load()`.
- The file uses `vcpu->run->mmio`, `vcpu->mmio_needed`, `vcpu->mmio_is_write`, `vcpu->arch.io_pc`, and `vcpu->arch.io_gpr` as its software MMIO transaction state.

## Control Flow
- PC update starts by checking `CAUSEF_BD`. If the fault occurred in a delay slot, `kvm_compute_return_epc()` decodes the branch/jump form and computes the architecturally correct resume PC; otherwise the PC simply advances by 4.
- Count virtualization maps monotonic host time into a 32-bit guest CP0_Count stream. Reads return either a static guest count when disabled or a dynamically scaled count when running. Compare handling freezes the timer, preserves or acknowledges pending timer interrupts, updates `GTOffset`, then restarts timing consistently.
- Disable/enable logic exists in two layers: guest-visible `Cause.DC` and KVM-only `count_ctl.DC`. The implementation keeps guest time continuous across both.
- `kvm_mips_emul_wait()` records a WAIT exit, halts the VCPU if nothing is pending, and opens an IRQ window for userspace if the VCPU becomes runnable while halted.
- Store emulation updates the guest PC first, translates badvaddr to GPA through `kvm_mips_callbacks->gva_to_gpa()`, formats the outgoing data according to the specific instruction variant, and either completes via `kvm_io_bus_write()` or returns `EMULATE_DO_MMIO`.
- Load emulation computes the resume PC in advance, captures destination register metadata, formats the MMIO request, and either completes synchronously via `kvm_io_bus_read()` plus `kvm_mips_complete_mmio_load()` or returns to userspace for deferred completion.

## Dependencies
- Depends on `interrupt.h` for interrupt queueing semantics and on `trace.h` for exit tracing.
- Uses generic KVM facilities such as `kvm_io_bus_read/write()`, `kvm_vcpu_halt()`, `kvm_faultin`-style MMIO paths through `struct kvm_run`, and hrtimer services.
- Relies on architecture callback hooks in `kvm_mips_callbacks` for GPA translation and timer interrupt enqueue/dequeue operations.
- Uses MIPS instruction decode layouts from `asm/inst.h` and host CP0 state recorded during guest exit.

## Integration Points
- Called from exit handling in `mips.c` through callback-driven exception handlers.
- Feeds MMIO requests to userspace via `struct kvm_run.mmio` when in-kernel devices do not satisfy the access.
- Count/Compare state is consumed by VCPU load/put, guest timer interrupt delivery, and VZ timer ownership helpers such as `kvm_vz_lose_htimer()` and `kvm_vz_acquire_htimer()`.
- Tracepoints such as `trace_kvm_exit(vcpu, KVM_TRACE_EXIT_WAIT)` make this file a major producer of observability data.

## Risks
- Branch-delay recovery is instruction-decoder heavy and incomplete for unsupported forms; any missing decode returns `EMULATE_FAIL`, which can surface as hard guest failures.
- Timer code is concurrency-sensitive: it coordinates hrtimer expiry, CP0 cause bits, and GTOffset updates while avoiding lost interrupts or backward guest time jumps.
- MMIO emulation has many partial-load/store cases (`lwl`, `lwr`, `ldl`, `ldr`, `swl`, `swr`, `sdl`, `sdr`), so endian or sign-extension mistakes would be subtle and guest-visible.
- Loongson-specific `ldc2`/`sdc2` overrides add platform-specific behavior that is easy to overlook during generic MIPS debugging.
- The bad-instruction helpers require CPUs with `BadInstr`/`BadInstrP`; the code warns and fails when those facilities are absent.

## Test/Build Signals
- Emits exit traces for WAIT and other emulated cases through `trace.h`.
- Maintains VCPU statistics such as `wait_exits`, which are visible through KVM stats.
- The Count/Compare path has clear runtime signals: pending timer interrupts are queued through callbacks and compare timer wakeups are observable through guest timer behavior.
- Unsupported instructions log `kvm_err()` messages with the raw instruction word, which is the most direct failure signal for missing emulation coverage.
