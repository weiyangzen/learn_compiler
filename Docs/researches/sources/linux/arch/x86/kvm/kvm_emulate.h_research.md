# Research: sources/linux/arch/x86/kvm/kvm_emulate.h

## Purpose
This header defines the contract and core data structures for KVM's generic x86 instruction decoder/emulator. It is the interface between emulator logic and KVM/x86 backend services such as register access, memory access, intercept handling, segment state, control registers, and I/O emulation.

## Important APIs/data structures
- `struct x86_exception` carries decoded fault information including vector, error code, nested page-fault metadata, and exit qualification.
- `struct x86_instruction_info` summarizes a decoded instruction for nested-intercept decisions.
- `struct x86_emulate_ops` is the main callback table: register access, standard/emulated memory access, PIO, segment/GDT/IDT access, CR/DR/MSR access, CPUID, intercepts, SMM, XCR, address checks, and more.
- `struct operand`, `struct fetch_cache`, `struct read_cache`, and `struct x86_emulate_ctxt` hold decode state, cached registers, operands, instruction prefixes, and execution mode.
- Public functions include `x86_decode_insn()`, `x86_emulate_insn()`, `emulator_task_switch()`, `emulate_int_real()`, cache invalidation/writeback helpers, and `emulator_can_use_gpa()`.
- Inline register-cache helpers `reg_read()`, `reg_write()`, and `reg_rmw()` manage emulator-local GPR caching.

## Control flow
- A caller populates `x86_emulate_ctxt`, installs `x86_emulate_ops`, initializes decode caches, and calls `x86_decode_insn()`/`x86_emulate_insn()`.
- During decode/emulation, the emulator lazily pulls GPRs through `ops->read_gpr`, caches them in `_regs[]`, and marks them dirty when writes occur.
- Memory accesses are split between standard memory and emulated/special memory callbacks, allowing device/MMIO emulation to coexist with normal guest memory references.
- Nested virtualization or vendor backends can veto or transform instruction handling through `ops->intercept()` using `x86_instruction_info`.
- On completion, callers may write back dirty cached registers and inspect `ctxt->exception` or return codes such as `X86EMUL_PROPAGATE_FAULT`, `X86EMUL_RETRY_INSTR`, or `EMULATION_INTERCEPTED`.

## Dependencies
- Depends on descriptor definitions, FPU vector types, KVM/arch types for `gva_t` and `gpa_t`, and backend-provided callbacks.
- The header is backend-neutral within x86, but it assumes a full KVM/x86 environment around it.

## Integration points
- Used by KVM instruction emulation paths for MMIO, intercepted privileged instructions, nested virtualization, task switching, and exception injection.
- Backends plug in vendor-specific behavior through the ops table rather than editing emulator core logic.
- Intercept enumeration and instruction-info structures connect directly to nested VMCS/VMCB interception logic.

## Risks
- The interface is large and callback-heavy, so partially implemented `x86_emulate_ops` tables can create subtle correctness gaps.
- Cached register state exists both in the emulator context and the vCPU; callers must manage invalidation/writeback correctly.
- The emulator distinguishes standard vs emulated memory with strong assumptions about which operand faults; violating those assumptions can produce incorrect device/MMIO behavior.
- Address canonicality, GPA validity, and exception propagation are security-sensitive and guest-visible.

## Test/build signals
- Numerous status codes and strongly typed callback signatures make unit-style reasoning possible even though most validation is integration-heavy.
- `KVM_EMULATOR_BUG_ON()` provides a structured way to escalate impossible conditions into backend-visible VM bugs.
- `BUILD_BUG_ON()` checks in `reg_write()` validate that dirty/valid bitmaps can actually represent all emulated GPRs.
