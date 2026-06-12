# Research: sources/linux/arch/x86/coco/tdx/tdcall.S

## Purpose
This file defines the low-level assembly stubs that issue `TDCALL` from a TDX guest. It adapts the generic `TDX_MODULE_CALL` macro from the VMX TDX support code into guest-side entry points with different register-save conventions.

## Important APIs/Data Structures
- `__tdcall`: executes a TDCALL using RCX/RDX/R8-R11 as inputs and returns status in `RAX`.
- `__tdcall_ret`: same call model, but also stores output registers back into the caller-provided `struct tdx_module_args`.
- `__tdcall_saved_ret`: full register-save variant used for calls such as `TDG_VP_VMCALL`.
- Includes the shared macro body from `../../virt/vmx/tdx/tdxcall.S`.

## Control Flow
Each symbol is a thin ABI shim that maps the function arguments (`fn` in `RDI`, `args` in `RSI`) into the `TDX_MODULE_CALL` macro. The macro performs the actual register marshaling, `TDCALL` instruction issuance, optional output capture, and status return. There is no branching logic beyond the macro parameterization (`ret=1`, `saved=1`).

## Dependencies
- Requires the macro definitions in the imported VMX-side `tdxcall.S`.
- Depends on `struct tdx_module_args` layout matching what the macro expects.
- Uses kernel asm linkage helpers and the `.noinstr.text` section.

## Integration Points
- `tdx.c` and `tdx-shared.c` call these stubs for TD module leaves and TDVMCALL hypercalls.
- This file is the only direct bridge from C code in this subset to the architectural `TDCALL` instruction.

## Risks
- ABI drift between `struct tdx_module_args`, the macro implementation, and the documented leaf calling conventions would break every TDX operation.
- Since this is `noinstr` assembly, faults are difficult to diagnose and usually fatal.

## Test/Build Signals
- Build signal is successful assembly and link resolution for `__tdcall*` symbols.
- Runtime signal is indirect: all TDX metadata reads, report/RTMR operations, VE handling, and hypercalls depend on these stubs functioning.
