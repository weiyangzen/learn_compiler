# Research: sources/linux/arch/x86/kvm/emulate.c

## Purpose

This file is KVM's generic x86 instruction decoder and software emulator. It decodes legacy, two-byte, three-byte, MMX/SSE/AVX, control-transfer, system, and privileged instructions, translates segmented operands into linear addresses, performs permission checks, dispatches emulation handlers, writes back register or memory results, and propagates architectural faults when emulation cannot continue.

## Important APIs/data structures

- The opcode metadata model is built around `struct opcode`, `struct group_dual`, `struct gprefix`, `struct escape`, `struct instr_dual`, and `struct mode_dual`. These tables encode operand kinds, prefixes, privilege/intercept requirements, and the execute callback for each opcode form.
- `enum x86_transfer_type` and `enum rex_bits` encode control-transfer context and REX decoding state.
- Core decode/execute entry points are `x86_decode_insn()`, `x86_emulate_insn()`, `emulate_int_real()`, `emulator_task_switch()`, `emulator_invalidate_register_cache()`, `emulator_writeback_register_cache()`, and `emulator_can_use_gpa()`.
- Addressing and memory helpers include `__linearize()`, `linearize()`, `segmented_read()`, `segmented_write()`, `segmented_cmpxchg()`, `decode_modrm()`, `decode_operand()`, and `decode_imm()`.
- Register-cache helpers `writeback_registers()` and `invalidate_registers()` coordinate deferred GPR synchronization via `ctxt->ops->write_gpr(...)`.
- Permission/fault helpers such as `emulate_gp()`, `emulate_ud()`, `emulate_nm()`, `check_cr_access()`, `check_dr_read()`, `check_perm_in()`, and `check_perm_out()` encode architectural rejection behavior.
- There is a large body of `em_*` execution helpers for concrete instructions, including stack operations, segment loads, syscalls, TSS/task switches, CPUID/MSR/CR/DR instructions, FXSAVE/FXRSTOR/XSETBV, and string/branch operations.

## Control flow

- Decoding starts in `x86_decode_insn()`. It initializes fetch state, derives default operand/address sizes from the current execution mode, consumes legacy prefixes and REX/VEX state, selects the opcode table entry, resolves grouped opcodes, decodes ModRM/SIB and operands, and records flags such as branch-ness, alignment rules, intercept type, and privileged/unsupported behavior.
- During decode, the emulator already rejects several categories: unsupported VEX maps, CET-sensitive indirect branch or shadow-stack instructions when CET is enabled, instructions that are not supposed to be emulated on a #UD trap path, and malformed prefix combinations.
- Execution then flows through `x86_emulate_insn()`. It validates lock-prefix legality, enforces mode restrictions (`No64`, `Prot`, `Priv`, `PrivUD`), checks AVX/SSE/MMX enablement and xcr/cr0/cr4 state, performs optional intercept callbacks, and handles REP-string early termination.
- Source and destination memory operands are fetched through `segmented_read()` unless the opcode flags suppress memory access or allow a write-only optimization (`Mov`/`NoAccess`). Address translation funnels through `__linearize()`, which enforces canonical-address checks, segment limit/type rules, and alignment requirements before delegating to `ctxt->ops->read_std()` / `write_std()`.
- If an instruction has a dedicated execute callback, `x86_emulate_insn()` calls it. Otherwise it falls back to compact switch-based handling for selected simple opcodes and short/two-byte control-flow families.
- After execution, writeback is explicit. `writeback()` routes register, memory, MMX, XMM, and YMM results to the proper sink, including locked `cmpxchg` semantics for memory destinations. String instructions then adjust RSI/RDI/RCX and may request `EMULATION_RESTART` for long REP iterations.
- Special subsystems have their own deeper flows:
- Segment loads use `__load_segment_descriptor()` to read GDT/LDT descriptors, validate type/DPL/RPL/presence/CET constraints, mark descriptors accessed, and install them through `ctxt->ops->set_segment(...)`.
- Task switching uses `emulator_do_task_switch()`, which validates TSS descriptors, saves current state into the old TSS, loads the new TSS, updates busy bits and NT/TS flags, optionally pushes an error code, and clears local debug state in DR7.
- FPU state instructions (`em_fxsave()`, `em_fxrstor()`) rely on `kvm_fpu_get()/put()` and inline assembly, with `fxregs_fixup()` preserving host-only XMM lanes the guest does not provide.
- CPUID/MSR/CR/DR/system-call helpers are thin adapters around `ctxt->ops`, but they still enforce architectural preconditions like CPUID faulting, SYSENTER/SYSCALL mode rules, UMIP checks, and XSETBV gating on CR4.OSXSAVE.

## Dependencies

- It depends on `<linux/kvm_host.h>`, `kvm_cache_regs.h`, and `kvm_emulate.h` for emulator context definitions and callbacks.
- It uses x86 architectural helpers from `<asm/debugreg.h>`, `<asm/nospec-branch.h>`, `<asm/ibt.h>`, and `<asm/text-patching.h>`.
- Internal collaborators include `x86.h`, `tss.h`, `mmu.h`, and `pmu.h`.
- Vector register read/write paths depend on the helpers from [`sources/linux/arch/x86/kvm/fpu.h`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/x86/kvm/fpu.h).
- CPUID, MSR, control-register, APIC, MMU, I/O, segment, and fault injection behavior are all abstracted through `struct x86_emulate_ops`, making this file a policy-heavy consumer of backend-provided vCPU operations.

## Integration points

- The MMU and fault handlers use this emulator when KVM must complete an instruction in software instead of re-entering hardware execution.
- Backend virtualization code provides the `x86_emulate_ops` methods that bridge this generic emulator to VMX/SVM/KVM-vCPU state, including memory access, register reads/writes, intercepts, MSR/CR/DR access, segment tables, and CPUID queries.
- The CPUID path integrates with `cpuid.c` through `ctxt->ops->get_cpuid(...)`, while FPU-heavy opcodes integrate with `fpu.h` for MMX/SSE/AVX register access.
- Task switching, interrupts, and far control transfers integrate tightly with descriptor-table state and TSS handling, which makes this file central to emulating protected-mode corner cases.
- The file also acts as a policy boundary for features KVM intentionally refuses to emulate, such as CET shadow stack and indirect branch tracking side effects in contexts where hardware support would be required.

## Risks

- This is a high-complexity decoder/emulator with multiple architectural modes, operand widths, prefix rules, and privilege models. Small decode mistakes can become guest-visible correctness bugs or security issues.
- Memory semantics are subtle: `NoAccess`, `Mov`, `Lock`, `SrcWrite`, `NoWrite`, RIP-relative fixups, and segmented addressing each alter how and when accesses happen.
- The file intentionally declines some architecturally possible cases as `X86EMUL_UNHANDLEABLE` or `EMULATION_FAILED` rather than risk incorrect emulation, notably unsupported CET behavior, some SYSENTER/SYSCALL combinations, certain AVX maps, and protected-mode interrupt flows.
- FPU/MMX/SSE/AVX instructions must coordinate host register ownership carefully. The `kvm_fpu_get()/put()` boundaries and `fxregs_fixup()` logic prevent host corruption, but they make this code sensitive to preemption/FPU-state assumptions.
- Descriptor loading and task switching are especially fragile because faults can occur mid-transition. The code distinguishes old-task and new-task fault contexts and explicitly marks the far-call failure case as memory-tainting if stack writes already happened.

## Test/build signals

- The file is filled with explicit architectural assertions and defensive returns: `KVM_EMULATOR_BUG_ON(...)`, `WARN_ON_ONCE(...)`, `BUG()`, and many `X86EMUL_*` result codes make failure modes first-class.
- Decode tables are compile-time initialized and exercised through common entry points (`x86_decode_insn()` and `x86_emulate_insn()`), which is a strong signal that table integrity is part of build-time correctness.
- Runtime observability exists through intercept stages, exception propagation in `ctxt->exception`, and the separation between `EMULATION_OK`, `EMULATION_FAILED`, `EMULATION_RESTART`, and `EMULATION_INTERCEPTED`.
- There are no in-file tests; the strongest build/test signals are the extensive architectural guardrails, typed opcode metadata, and explicit refusal to emulate unsupported feature combinations rather than silently approximating them.
