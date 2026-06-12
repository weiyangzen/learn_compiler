# Research: sources/linux/arch/powerpc/kernel/exceptions-64s.S

## Purpose
This file implements the 64-bit Book3S "server" exception model: real-mode and virtual-mode vector entries, trampoline code, masked-interrupt handling, KVM guest interception, and some return-path hardening helpers. It is intended to be included from [head_64.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/head_64.S) because many handlers rely on absolute placement in fixed sections.

## Important APIs/Data Structures
- Fixed-section macros such as `EXC_REAL_BEGIN`, `EXC_VIRT_BEGIN`, `TRAMP_REAL_BEGIN`, and `TRAMP_VIRT_BEGIN` define the physical/virtual vector layout.
- Interrupt-definition macros (`INT_DEFINE_BEGIN/END`, `do_define_int`, `GEN_BRANCH_TO_COMMON`) describe per-vector properties like HSRR use, KVM testing, soft-mask semantics, and whether common handling runs in real mode.
- `KVMTEST` is the central guest/host routing hook, consulting `HSTATE_IN_GUEST` in the PACA.
- `MASKED_INTERRUPT` generates out-of-line replay logic for interrupts taken while `irq_soft_mask` blocks delivery.
- `do_uaccess_flush`, `enable_machine_check`, and the local `disable_machine_check` are exported helpers for mitigation and machine-check state transitions.
- PACA fields such as `PACAKBASE`, `PACAIRQHAPPENED`, `PACA_EXRFI`, and KVM state slots are the primary data structures used before full C code runs.

## Control Flow
- Hardware vectors land in fixed real or virt sections, where tiny entry stubs preserve minimal state and decide between several paths.
- Depending on vector configuration, entry may:
  - route immediately to KVM if the CPU was in guest context,
  - divert to a masked-interrupt helper if soft-masking forbids immediate delivery,
  - branch into an early real-mode handler for events like machine checks,
  - or switch toward common relocated kernel handlers.
- The macro-generated common path reconstructs a full interrupt frame in relocated code and then dispatches to the appropriate higher-level handler.
- Separate trampoline sections provide return-side helpers and special fallback flows, including `rfi_flush_fallback`, `hrfi_flush_fallback`, and `rfscv_flush_fallback`, which perform displacement-based L1D flushing before architectural return instructions.
- `do_uaccess_flush` is a patchable helper section for user-access flush mitigation.
- The tail of the file closes the fixed vector/trampoline sections and provides explicit helpers to enable or disable machine checks by editing SRR state and returning through `RFI_TO_KERNEL`.

## Dependencies
- Depends on `asm/exception-64s.h`, `asm/head-64.h`, `asm/hw_irq.h`, `asm/kup.h`, `asm/feature-fixups.h`, and `asm/ptrace.h`.
- Requires PACA definitions, fixed-section/linker support, and CPU feature patching support from the surrounding 64-bit powerpc build.
- Uses KVM-specific interfaces when `CONFIG_KVM_BOOK3S_64_HANDLER` is enabled and cpuidle/soft-mask state from PACA fields.

## Integration Points
- Included directly by [head_64.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/head_64.S) for Book3S builds, making it part of the kernel’s earliest text layout.
- Interfaces with generic interrupt/C handlers through the standard register-frame contract established by the generated common paths.
- Integrates with KVM guest exit/interrupt handling, KUAP/KUP enforcement, and speculative-execution mitigations on the return path.
- The `__end_interrupts` placement matters for relocatable-kernel copying performed by early boot code.

## Risks
- The file is dominated by macro-generated code and fixed offsets, so small edits can silently change vector reachability or section sizing.
- Real-mode vs virt-mode entry is architecture- and firmware-state-sensitive; incorrect assumptions can break interrupts only under specific MMU/KVM combinations.
- Return-path flushing helpers are mitigation code, so regressions may be security-relevant rather than merely functional.
- Because the file is included into another assembly unit, symbol placement and absolute-address assumptions are fragile across refactors.

## Test/Build Signals
- Build coverage depends on Book3S 64-bit server configurations and optional `CONFIG_KVM_BOOK3S_64_HANDLER`.
- Successful assembly requires fixed-section macros, PACA offsets, and feature-fixup machinery to stay consistent with headers.
- Runtime signals would be successful boot, functioning interrupts in real and AIL/virtual modes, KVM guest interrupt routing, soft-mask replay behavior, and machine-check enable/disable transitions.

