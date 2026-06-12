# Research: sources/linux/arch/x86/kvm/vmx/vmx_ops.h

## Purpose
`vmx_ops.h` provides the low-level VMX instruction wrappers and VMCS accessor layer for the KVM Intel backend. It abstracts VMREAD, VMWRITE, VMCLEAR, VMPTRLD, INVVPID, and INVEPT into inline C helpers that handle hardware failure paths, exception fixups, type-safe field-width validation, and Hyper-V enlightened VMCS substitution.

## Important APIs/Data Structures
The file declares error handlers `vmread_error()`, `vmwrite_error()`, `vmclear_error()`, `vmptrld_error()`, `invvpid_error()`, and `invept_error()`. These are called on VMX instruction failure paths after inline assembly detects VMfail conditions.

The `vmcs_check16()`, `vmcs_check32()`, `vmcs_check64()`, and `vmcs_checkl()` helpers are compile-time validators for VMCS field encodings. They use `BUILD_BUG_ON_MSG` to reject accessor/field-width mismatches when the field constant is known at compile time.

`__vmcs_readl()` is the native VMREAD primitive. It emits inline assembly to execute `vmread`, routes VMfail to `vmread_error()`, routes exceptions to `kvm_spurious_fault()`, and returns zero on failure. The exact assembly sequence varies depending on `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, with the fallback path using a trampoline to preserve registers while still enabling instrumentation.

The typed accessors `vmcs_read16()`, `vmcs_read32()`, `vmcs_read64()`, and `vmcs_readl()` layer field-width checking on top of `__vmcs_readl()` and switch to `evmcs_read*()` when `kvm_is_using_evmcs()` is true. The write side mirrors this design through `__vmcs_writel()`, `vmcs_write16()`, `vmcs_write32()`, `vmcs_write64()`, and `vmcs_writel()`.

`vmcs_clear_bits()` and `vmcs_set_bits()` implement read-modify-write updates for non-64-bit fields, again with eVMCS-aware behavior.

The wrappers `vmcs_clear()` and `vmcs_load()` expose `VMCLEAR` and `VMPTRLD` semantics. `vmcs_load()` is especially important because it transparently calls `evmcs_load()` instead of native `VMPTRLD` when Hyper-V enlightened mode is active.

The invalidation helpers `__invvpid()` and `__invept()` package their operands into Intel-defined descriptor layouts before executing the corresponding VMX instructions. Higher-level helpers such as `vpid_sync_vcpu_single()`, `vpid_sync_vcpu_global()`, `vpid_sync_context()`, `vpid_sync_vcpu_addr()`, `ept_sync_global()`, and `ept_sync_context()` choose the correct invalidation scope based on hardware capability and supplied context.

## Control Flow
VMCS access flows through a two-stage dispatch. First, each public accessor validates that the caller is using an accessor width compatible with the VMCS field encoding. Second, it checks `kvm_is_using_evmcs()`. If enlightened mode is enabled, the accessor uses the memory-backed eVMCS helpers from `vmx_onhyperv.h`; otherwise it executes native VMX instructions.

Native instruction error handling is embedded directly in the assembly wrappers. The `vmx_asm1` and `vmx_asm2` macros execute the instruction, branch to an `error` label on VMfail, call the corresponding `*_error()` handler inside `instrumentation_begin()/instrumentation_end()`, and branch to a `fault` label that invokes `kvm_spurious_fault()` on exceptions caught by the exception table. That gives callers a void-returning API while still surfacing hardware misuse through diagnostics.

`__vmcs_readl()` has an additional split for compiler capability. If `CONFIG_CC_HAS_ASM_GOTO_OUTPUT` is available, it uses a direct asm-goto-output sequence. Otherwise it falls back to a trampoline-based path that preserves register state and explicitly pushes the field and fault flag on the stack before calling `vmread_error_trampoline`.

VPID and EPT invalidation flows are capability-aware. `vpid_sync_context()` prefers single-context `INVVPID` when supported and falls back to global invalidation otherwise. `vpid_sync_vcpu_addr()` prefers individual-address invalidation and falls back to the broader context helper. `ept_sync_context()` similarly chooses context-scoped `INVEPT` when available and global invalidation otherwise.

## Dependencies
The header depends on speculative-execution support from `<linux/nospec.h>`, architecture VMX definitions from `<asm/vmx.h>`, VMX-on-Hyper-V support from `vmx_onhyperv.h`, VMCS structure definitions from `vmcs.h`, and the broader x86 KVM helpers in `../x86.h`.

Its inline assembly paths depend on kernel exception-table macros, instrumentation hooks, and VMX capability probes such as `cpu_has_vmx_invvpid_single()`, `cpu_has_vmx_invvpid_individual_addr()`, and `cpu_has_vmx_invept_context()`. The file also assumes access to address-translation helpers like `__pa()` and to types like `struct vmcs`, `gva_t`, and `u64`.

## Integration Points
This header is the lowest shared layer used by VMX code that needs to inspect or program VMCS state. `vmx.h` includes it and builds higher-level helpers on top of it. Any VMX lifecycle, exit handling, nested virtualization, or MMU path that needs a VMCS field or invalidation operation is expected to route through these interfaces.

Its eVMCS integration is explicit: all typed VMCS accessors and `vmcs_load()` defer to `vmx_onhyperv.h` when the static key indicates that enlightened mode is active. That makes this file the main switching fabric between native Intel VMX instructions and the Hyper-V paravirtual replacement path.

The invalidation helpers connect VMX execution to KVM's MMU and TLB maintenance logic, since EPT and VPID invalidations are required after address-space, translation, or tagging changes.

## Risks
This file sits directly on top of privileged hardware instructions, so small mistakes have outsized consequences. A bad VMCS field encoding or wrong-width accessor can corrupt VMCS state, but the compile-time checks only protect constant fields; dynamically computed fields still rely on caller discipline.

The eVMCS substitution path changes semantics from hardware instructions to memory accesses. If callers assume native VMX side effects beyond the documented field update behavior, enlightened mode could diverge in subtle ways.

The fallback asm path without `CONFIG_CC_HAS_ASM_GOTO_OUTPUT` is more intricate because it uses a trampoline and manual stack manipulation. That makes it more fragile with respect to calling convention, instrumentation, and compiler interaction.

VPID/EPT invalidation helpers intentionally degrade to broader scopes when fine-grained capabilities are unavailable. That preserves correctness but can introduce hidden performance cliffs if higher layers assume precise invalidation is always available.

## Test/Build Signals
This header contains extensive build-time validation via `BUILD_BUG_ON_MSG`, which is the strongest signal that constant VMCS field accesses are type-correct. It also has compile-path variation based on `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_X86_64`, and Hyper-V configuration, so successful builds across those combinations matter.

Runtime signals come from `vmread_error()`, `vmwrite_error()`, `vmclear_error()`, `vmptrld_error()`, `invvpid_error()`, `invept_error()`, and `kvm_spurious_fault()`. Hitting those paths indicates incorrect VMX instruction usage, bad current-VMCS state, or exceptional hardware behavior. Correct operation is therefore implied by stable VMCS access and successful TLB/tag invalidation during VM lifecycle and MMU transitions.
