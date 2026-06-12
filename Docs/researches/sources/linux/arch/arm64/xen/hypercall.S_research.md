# Research: sources/linux/arch/arm64/xen/hypercall.S

## Purpose
This assembly source provides low-level callable routines for the architecture, with control encoded directly in labels and register-level calling conventions. Primary exported entry points include HYPERVISOR_##hypercall, HYPERVISOR_dm_op, privcmd_call. The leading comments indicate: hypercall.S Xen hypercall wrappers Stefano Stabellini <stefano.stabellini@eu.citrix.com>, Citrix, 2012.

## Important APIs/Data Structures
Callable routines: HYPERVISOR_##hypercall, HYPERVISOR_dm_op, privcmd_call. Notable macros/constants: XEN_IMM, HYPERCALL_SIMPLE, HYPERCALL0, HYPERCALL1, HYPERCALL2, HYPERCALL3, HYPERCALL4, HYPERCALL5. Direct header dependencies start with: linux/linkage.h, asm/assembler.h, asm/asm-uaccess.h, xen/interface/xen.h.

## Control Flow
Control flow is register- and label-driven, with explicit prologue/epilogue handling, branches on condition codes, and direct jumps or returns instead of structured C statements. Hypercall wrappers mainly load the Xen call number, optionally enable user-memory access, execute `hvc`, and return the result in the standard register.

## Dependencies
The file directly includes linux/linkage.h, asm/assembler.h, asm/asm-uaccess.h, xen/interface/xen.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Assembly routines depend on ABI-specific register conventions, macros from included headers, and exact symbol names expected by C callers or subsystem glue code.

## Integration Points
These routines integrate through exported symbols such as HYPERVISOR_##hypercall, HYPERVISOR_dm_op, privcmd_call, which are called from C code, trap vectors, or subsystem wrappers expecting exact calling conventions.

## Risks
Register-save mistakes, stack-frame mismatches, or ABI drift can cause silent corruption that ordinary C type checking cannot catch. User-memory or privilege-boundary handling is visible here, which raises the risk of security-sensitive access-control regressions.

## Test/Build Signals
Build validation is assembly and link success under the active ABI, followed by runtime exercise of the exported entry points or trap/hypercall paths. Runtime-oriented smoke points include: HYPERVISOR_##hypercall, HYPERVISOR_dm_op, privcmd_call.
