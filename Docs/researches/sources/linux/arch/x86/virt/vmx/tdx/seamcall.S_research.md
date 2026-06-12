# Research: sources/linux/arch/x86/virt/vmx/tdx/seamcall.S

## Purpose
- Supplies architecture-specific assembly needed for low-level x86 control transfer, state save/restore, or binary layout.

## Important APIs/Data Structures
- Key local symbols: SYM_FUNC_START(__seamcall), SYM_FUNC_START(__seamcall_ret), SYM_FUNC_START(__seamcall_saved_ret)
- Exposed or relied-on interfaces are informed by includes such as: linux/linkage.h, asm/frame.h, tdxcall.S

## Control Flow
- Control flow is encoded in assembly entry points, jumps, and calling conventions in this file.

## Dependencies
- Direct includes: linux/linkage.h, asm/frame.h, tdxcall.S

## Integration Points
- Integrates with x86 virtualization support for KVM, SEV/SNP, or TDX-related control paths.
- Its integration surface is symbol-level linkage from adjacent C/assembly code and the final linked image layout.

## Risks
- Low-level layout or register-state mistakes can fail early boot, CPU bring-up, or virtualization transitions in ways that are hard to debug.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
