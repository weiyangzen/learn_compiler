# Research: sources/linux/arch/x86/virt/vmx/tdx/tdxcall.S

## Purpose
Implements the low-level x86 assembly wrappers for TDX `TDCALL` and host-side `SEAMCALL` instructions. It is the ABI bridge that marshals `struct tdx_module_args` into registers, executes the instruction, and copies outputs back to memory.

## Important APIs/Data Structures
- `TDX_MODULE_CALL` macro parameterized by `host`, `ret`, and `saved`.
- Raw instruction encodings for `tdcall` and `seamcall` to support assemblers that may lack mnemonic support.
- Register save/restore protocol for callee-saved registers plus `RDI/RSI` when a leaf needs the extended register set.
- Error handling labels for `VMfailInvalid`, `#GP`, and `#UD`, converting trap conditions into software TDX error codes.

## Control Flow
The wrapper moves the leaf ID from `RDI` to `RAX`, loads argument registers from the supplied struct, optionally saves ABI-mandated callee-saved registers, then executes `seamcall` or `tdcall`. If output capture is requested, it writes return registers back to the structure. Host-side SEAMCALL paths additionally detect carry-flag `VMfailInvalid`, use an exception table to catch `#GP/#UD`, synthesize `TDX_SW_ERROR`-style status codes, and return through a common cleanup path. For saved/returning calls, it also zeroes guest-shared registers to reduce speculative use of stale guest/VMM values.

## Dependencies
- Uses `asm-offsets.h` field offsets for `struct tdx_module_args`.
- Requires constants from `asm/tdx.h` such as `TDX_SEAMCALL_VMFAILINVALID` and `TDX_SW_ERROR`.
- Integrated by C wrappers in `tdx.c` and related TDX code.

## Integration Points
- All higher-level TDX host/guest C helpers ultimately depend on these wrappers for correct register ABI handling.
- The exception-table path is part of host robustness: C callers see encoded TDX errors rather than raw CPU faults.

## Risks
- Any mismatch between structure offsets and register expectations will silently corrupt arguments/results.
- The file handles security-sensitive register clearing and fault translation; regressions here affect both correctness and attack surface.
- Different leaves have different clobber behavior, so the macro's `saved/ret` modes must match the actual leaf wrapper definitions.

## Test/Build Signals
- The source notes binutils support expectations and works around them with raw opcodes.
- There are no self-tests here; validation is through successful TDX bring-up and KVM guest operations that exercise the wrappers.
- Exception-table handling and explicit comments about speculation mitigation are strong maintenance signals for review.
