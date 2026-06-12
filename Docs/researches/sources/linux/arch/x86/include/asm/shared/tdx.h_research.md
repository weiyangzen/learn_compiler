# Research: sources/linux/arch/x86/include/asm/shared/tdx.h

## Purpose
Provides a declaration-heavy architecture header for Intel TDX guest/module interface. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `tdx_module_args`
- Functions/helpers surfaced here: `__tdcall`, `__tdcall_ret`, `__tdcall_saved_ret`, `__tdx_hypercall`, `tdx_accept_memory`, `_tdx_hypercall`, `hcall_func`
- Notable macros/constants: `_ASM_X86_SHARED_TDX_H`, `TDX_HYPERCALL_STANDARD`, `TDX_CPUID_LEAF_ID`, `TDX_IDENT`, `TDG_VP_VMCALL`, `TDG_VP_INFO`, `TDG_MR_RTMR_EXTEND`, `TDG_VP_VEINFO_GET`, `TDG_MR_REPORT`, `TDG_MEM_PAGE_ACCEPT`, `TDG_VM_RD`, `TDG_VM_WR`, ...

## Control Flow
The header exposes entry points such as `__tdcall`, `__tdcall_ret`, `__tdcall_saved_ret`, `__tdx_hypercall`, `tdx_accept_memory` that other x86 code calls as part of its runtime path. Inline helpers like `_tdx_hypercall`, `hcall_func` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SHARED_TDX_H`, `TDX_HYPERCALL_STANDARD`, `TDX_CPUID_LEAF_ID`, `TDX_IDENT` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/bits.h`, `linux/types.h`, `linux/compiler_attributes.h`
- Data/type definitions referenced directly: `tdx_module_args`

## Integration Points
- Acts as the call boundary for implementation units that provide `__tdcall`, `__tdcall_ret`, `__tdcall_saved_ret`, `__tdx_hypercall`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `tdx_module_args`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.
- The file participates in an ABI/shared contract, so compatibility matters more than local cleanliness.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere tdx.h is included.
- Link/build signal: providers and callers of `__tdcall`, `__tdcall_ret`, `__tdcall_saved_ret`, `__tdx_hypercall` must still agree on prototypes and calling convention.
