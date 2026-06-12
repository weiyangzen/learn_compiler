# Research: sources/linux/arch/x86/coco/sev/vc-handle.c

## Purpose
This file is the main SEV-ES `#VC` instruction-emulation and exception-dispatch implementation. It decodes intercepted instructions, emulates MSR/MMIO/IO/CPUID/TSC/debug-register operations through GHCB or local fallbacks, and provides the boot-time and runtime `#VC` IDT entry handlers.

## Important APIs/Data Structures
- Decode and memory helpers: `vc_decode_insn()`, `vc_read_mem()`, `vc_write_mem()`, `vc_slow_virt_to_phys()`.
- Emulation handlers: `__vc_handle_msr()`, `vc_handle_mmio()`, `vc_handle_ioio()` via included `vc-shared.c`, `vc_handle_cpuid()`, `vc_handle_rdtsc()`, `vc_handle_vmmcall()`, DR7 handlers, and monitor/mwait/wbinvd handlers.
- Exception plumbing: `vc_forward_exception()`, `vc_handle_exitcode()`, `vc_raw_handle_exception()`, `handle_vc_boot_ghcb()`.
- Entry points: `DEFINE_IDTENTRY_VC_KERNEL(exc_vmm_communication)` and `DEFINE_IDTENTRY_VC_USER(exc_vmm_communication)`.

## Control Flow
Both boot and runtime handlers build an `es_em_ctxt`, optionally decode the faulting instruction, and dispatch by SVM exit code. Handlers either emulate directly, issue a GHCB hypervisor call, synthesize a kernel exception, or request retry for repeat-string/MMIO progress. Runtime kernel-mode failures show registers and terminate the guest; user-mode failures send `SIGBUS`. Special cases handle early boot forwarding, nested-stack safety, `#DB` recursion avoidance, Secure TSC MSRs, and MMIO `MOVS` by splitting it into separate read/write accesses to provoke a more specific nested #VC.

## Dependencies
- Shared helpers from `vc-shared.c` and declarations from `internal.h`.
- x86 instruction-decoder APIs from `asm/insn*.h`.
- Trap handlers, CR3/page-table walkers, and GHCB protocol helpers.
- Per-CPU runtime state for DR7 virtualization and GHCB access.

## Integration Points
- Central consumer of GHCB acquisition from `noinstr.c`.
- Feeds failures into generic trap handlers (`exc_page_fault`, `exc_general_protection`, etc.).
- Exposes `__vc_handle_msr()` for Secure AVIC and other internal users in `core.c`.

## Risks
- Instruction decoding and operand reconstruction are security-critical; mismatched exit codes versus opcodes are explicitly rejected.
- User/kernel memory accesses are done in atomic context and intentionally avoid string helpers; mistakes can recurse indefinitely.
- Runtime kernel-mode failure path is fatal by design, so unsupported instructions or hypervisor protocol drift can brick the guest.

## Test/Build Signals
- Main runtime signal is whether SEV-ES guests survive intercepted instructions and MMIO/IO workloads.
- Error reporting is detailed: unsupported exit codes, decode failures, and VMM communication failures are all logged distinctly.
- Successful boot with both early and runtime #VC handling is the implicit integration test for this file.
