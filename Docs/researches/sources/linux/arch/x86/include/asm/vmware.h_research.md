# Research: sources/linux/arch/x86/include/asm/vmware.h

## Purpose
This header defines the x86 VMware hypercall ABI and provides inline helpers for issuing low-bandwidth and high-bandwidth hypercalls through I/O ports, `vmcall`, `vmmcall`, and TDX-specific calling conventions.

## Important APIs/data structures
- ABI constants include `VMWARE_HYPERVISOR_MAGIC`, hypercall ports, bandwidth and direction flags, command IDs such as `VMWARE_CMD_GETVERSION`, and CPUID feature bits for VMware call mechanisms.
- `vmware_hypercall_slow()` and `vmware_tdx_hypercall()` are out-of-line fallbacks or special-case entry points.
- `VMWARE_HYPERCALL` is an `ALTERNATIVE_2` patch site that selects port I/O, `vmcall`, or `vmmcall` based on CPU features.
- Inline helpers `vmware_hypercall1()`, `vmware_hypercall3()`, `vmware_hypercall4()`, `vmware_hypercall5()`, `vmware_hypercall6()`, and `vmware_hypercall7()` cover low-bandwidth call signatures.
- `vmware_hypercall_hb_out()` and `vmware_hypercall_hb_in()` implement high-bandwidth streaming hypercalls using `rep outsb` and `rep insb`, with `%ebp/%rbp` used for the sixth input.

## Control flow
Each low-bandwidth helper first checks whether the CPU is a TDX guest; if so, it delegates to `vmware_tdx_hypercall()` with the alternate register mapping. If not, and alternatives have not yet been patched in a non-module build, it falls back to `vmware_hypercall_slow()`. Otherwise it executes the inlined hypercall instruction sequence chosen by `VMWARE_HYPERCALL`. High-bandwidth helpers skip alternative patching entirely and always use the port-I/O path, with the comment explicitly stating they are unsupported on encrypted-memory guests.

## Dependencies
- Includes x86 CPU feature flags, alternatives patching helpers, and stringification macros.
- Depends on `cpu_feature_enabled()`, `alternatives_patched`, unwind-hint macros, `_ASM_BP`, and configuration distinctions between module and built-in code.
- The TDX path depends on `X86_FEATURE_TDX_GUEST`.

## Integration points
- VMware guest support code can issue hypervisor commands through these wrappers without duplicating fragile register-level assembly.
- Alternatives patching integrates hypercall dispatch with CPU feature detection so native `vmcall`/`vmmcall` can replace the I/O-port fallback.
- TDX-aware guest code integrates through the dedicated `vmware_tdx_hypercall()` ABI.

## Risks
- Hypercall ABIs are extremely register-sensitive. Any mismatch in argument order or clobbers would produce silent guest/hypervisor miscommunication.
- The helpers return raw hypervisor values and write multiple outputs through caller pointers, so callers must pass valid storage and interpret results correctly.
- High-bandwidth helpers are explicitly incompatible with encrypted-memory guests; ignoring that contract would break guest operation.
- Early-boot behavior depends on `alternatives_patched`; using the wrong path before alternatives are ready could fault or misbehave.

## Test/build signals
- Build signal: inline asm, alternative patch sites, and TDX-specific helpers must all compile across 32-bit and 64-bit x86 where supported.
- Runtime signal: VMware guests should be able to fetch version, frequency, vCPU info, and other hypervisor services through these wrappers.
- Feature signal: systems advertising `VMCALL` or `VMMCALL` support should patch away from the slower port-I/O instruction sequence.
