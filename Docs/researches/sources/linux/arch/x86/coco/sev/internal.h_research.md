# Research: sources/linux/arch/x86/coco/sev/internal.h

## Purpose
This private header defines the internal SEV/SEV-ES/SNP runtime contract shared by the SEV implementation files. It centralizes per-CPU runtime state, GHCB access helpers, SVSM accessors, and the small inline wrappers used in sensitive code paths.

## Important APIs/Data Structures
- `struct sev_es_runtime_data`: per-CPU GHCB page, backup GHCB, activity flags, and cached `dr7`.
- `struct ghcb_state`: tracks whether the caller borrowed the normal GHCB or had to spill to backup storage.
- Declarations for `__sev_get_ghcb()` / `__sev_put_ghcb()`, `verify_exception_info()`, `vc_forward_exception()`, `svsm_pval_pages()`, `svsm_perform_call_protocol()`, and `snp_svsm_vtpm_probe()`.
- Per-CPU declarations: `runtime_data`, `sev_vmsa`, `svsm_caa`, `svsm_caa_pa`.
- Inline helpers: `sev_es_rd_ghcb_msr()`, `sev_es_wr_ghcb_msr()`, `svsm_get_caa()`, `svsm_get_caa_pa()`, and `__pval_terminate()`.

## Control Flow
The header itself has no control flow, but it defines the runtime state machine used by the implementation. Callers disable interrupts, acquire a per-CPU GHCB via `__sev_get_ghcb()`, perform a GHCB or SVSM transaction, and release it with `__sev_put_ghcb()`. Page-validation failures funnel through `__pval_terminate()`, which emits a warning then terminates the guest.

## Dependencies
- Relies on SEV/SNP platform types from `asm/sev.h` and architecture MSR helpers.
- Uses global `sev_cfg` policy flags and per-CPU infrastructure.
- Assumes other compilation units provide boot/runtime SVSM CA pages and CPUID table access.

## Integration Points
- This is the glue layer between `core.c`, `noinstr.c`, `svsm.c`, `vc-handle.c`, and `vc-shared.c`.
- `svsm_get_caa*()` abstracts whether callers use the boot CA or per-CPU CA pages.
- The header exposes just enough state for exception handling, page validation, and MSR/GHCB access to remain consistent across files.

## Risks
- The GHCB reentrancy contract depends on callers disabling interrupts correctly; misuse can corrupt the live or backup GHCB.
- `dr7` is virtualized in software here; consumers must not assume hardware debug support exists.
- Inline termination helpers make failures abrupt, so any caller bug is effectively fatal.

## Test/Build Signals
- Pure header; build signal is successful inclusion by all SEV compilation units.
- Behavioral signal comes indirectly from nested-#VC handling, SVSM CA selection, and pvalidate failure reporting.
