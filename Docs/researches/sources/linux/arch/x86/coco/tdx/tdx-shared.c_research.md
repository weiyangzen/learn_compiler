# Research: sources/linux/arch/x86/coco/tdx/tdx-shared.c

## Purpose
This file provides shared low-level TDX guest helpers: accepting private pages through `TDG_MEM_PAGE_ACCEPT` and issuing generic TDVMCALL-style hypercalls through `__tdx_hypercall()`.

## Important APIs/Data Structures
- Page acceptance helpers: `try_accept_one()` and exported `tdx_accept_memory()`.
- Hypercall wrapper: `noinstr u64 __tdx_hypercall(struct tdx_module_args *args)`.
- Uses `struct tdx_module_args` and page-level enums such as `PG_LEVEL_4K`, `PG_LEVEL_2M`, and `PG_LEVEL_1G`.

## Control Flow
`tdx_accept_memory()` walks a GPA range from `start` to `end`, trying acceptance in descending granularity order (1G, then 2M, then 4K). `try_accept_one()` verifies alignment/length, encodes the page-size bits into `RCX`, and issues `__tdcall(TDG_MEM_PAGE_ACCEPT, ...)`. `__tdx_hypercall()` prepares the register-exposure bitmap, invokes `__tdcall_saved_ret(TDG_VP_VMCALL, ...)`, panics via `__tdx_hypercall_failed()` on transport failure, and otherwise returns the TDVMCALL status from `R10`.

## Dependencies
- Low-level TDCALL stubs from `tdcall.S`.
- TDX leaf constants and page-size encodings from `asm/tdx.h` and page-table helpers from `asm/pgtable.h`.

## Integration Points
- `tdx.c` uses `tdx_accept_memory()` during shared->private transitions and `__tdx_hypercall()` for most hypervisor-mediated emulation paths.
- The hypercall wrapper is the common substrate for MSR, CPUID, MMIO, I/O, HLT, quote, and fatal-error operations in the TDX runtime.

## Risks
- Acceptance failure blocks shared->private conversion and can leave ranges unusable.
- The hypercall wrapper treats transport failure as unrecoverable; if the TDX module/hypercall ABI is broken, the guest panics immediately.
- Large-page acceptance heuristics assume alignment and host support; partial failures fall back, but only within the allowed granularities.

## Test/Build Signals
- Runtime signal is successful memory acceptance during private remapping and working TDVMCALL-based emulation.
- Build signal is successful linkage against `__tdcall` and `__tdcall_saved_ret`.
