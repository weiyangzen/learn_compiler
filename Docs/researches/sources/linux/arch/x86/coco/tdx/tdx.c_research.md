# Research: sources/linux/arch/x86/coco/tdx/tdx.c

## Purpose
This is the main Intel TDX guest runtime implementation for x86. It sets up the guest confidential-computing model, exposes report/RTMR/quote helpers, handles `#VE` exceptions for kernel and limited user cases, manages shared/private page conversions, and integrates TDX-specific halt/kexec/platform hooks into the x86 core.

## Important APIs/Data Structures
- Public guest services: `tdx_kvm_hypercall()`, `tdx_mcall_get_report0()`, `tdx_mcall_extend_rtmr()`, `tdx_hcall_get_quote()`, `tdx_early_init()`, `tdx_handle_virt_exception()`, `tdx_get_ve_info()`, `tdx_early_handle_ve()`.
- VE handling helpers: `handle_halt()`, `read_msr()`, `write_msr()`, `handle_cpuid()`, `handle_mmio()`, `handle_io()`, `virt_exception_kernel()`, `virt_exception_user()`.
- Memory-conversion helpers: `tdx_map_gpa()`, `tdx_enc_status_changed()`, `tdx_enc_status_change_prepare()`, `tdx_enc_status_change_finish()`, `tdx_kexec_begin()`, `tdx_kexec_finish()`.
- Setup helpers: `tdx_setup()`, `disable_sept_ve()`, `reduce_unnecessary_ve()`, `tdx_announce()`.
- State: `atomic_long_t nr_shared`.

## Control Flow
`tdx_early_init()` identifies a TDX guest via CPUID, enables the TDX CPU caps, queries TD metadata with `TDG_VP_INFO`, computes the confidential-address mask, disables or reduces unnecessary #VEs, installs page-conversion hooks, overrides halt behavior, disables parallel bringup, and logs the environment. At runtime, `tdx_handle_virt_exception()` dispatches `#VE`s by exit reason: MSR/CPUID/I/O/HLT are emulated via TDVMCALL, EPT violations are treated as MMIO if the GPA is shared, and private-memory EPT violations are fatal. Shared/private conversions tell the VMM about GPA state changes and accept pages when returning to private. Kexec code walks direct mappings to force shared pages back to private before a new kernel runs.

## Dependencies
- Low-level TDCALL/TDVMCALL wrappers from `tdcall.S` and `tdx-shared.c`.
- x86 confidential-computing hooks (`cc_set_mask`, `x86_platform.guest.*`, `pv_ops.irq.*`).
- Instruction decoding helpers for MMIO and core trap support for `#VE` delivery.
- TDX ABI constants from `asm/tdx.h` and TDCS field definitions.

## Integration Points
- Exports attestation/report helpers for guest drivers.
- Installs x86 platform hooks for memory-encryption state changes, cache/TLB flush policy, kexec cleanup, and halt behavior.
- Calls `tdx_dump_attributes()` and `tdx_dump_td_ctls()` from `debug.c` during early boot.

## Risks
- `#VE` handling is central to TDX survivability; unsupported reasons or decoding failures quickly become guest-visible faults.
- Page-conversion ordering is delicate: the code is explicitly structured to avoid ever having a private mapping to shared memory.
- Hypercall retry/accounting and `nr_shared` tracking can drift, especially around kexec recovery or partial failures.
- `disable_sept_ve()` treats some misconfigurations as panic-worthy, so platform/firmware drift is not survivable.

## Test/Build Signals
- Boot signal: `tdx_early_init()` must identify TDX and print attribute/control logs.
- Runtime signal: successful `#VE` emulation for MMIO, I/O, HLT, CPUID, and MSR access, plus working quote/report interfaces.
- Error signals are explicit `pr_warn()`/`pr_err()` messages and panic paths for hypercall failure or unexpected private-memory EPT violations.
