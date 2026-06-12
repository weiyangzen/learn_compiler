# Research: sources/linux/arch/x86/mm/mem_encrypt_boot.S

## Purpose
Provides the tiny 64-bit assembly routine used to encrypt kernel memory in place during very early AMD SME boot, when the normal kernel text/data mapping cannot safely execute while it is being transformed.

## Important APIs/data structures
- `__pi_sme_encrypt_execute`: public entry that relocates a private copy of the worker routine into a decrypted work area and invokes it.
- `__enc_copy`: local worker routine copied into the work area before execution.
- Register contract:
  - `RDI` encrypted mapping
  - `RSI` decrypted mapping
  - `RDX` length or page-table physical address depending on stage
  - `RCX` work area / length depending on stage
  - `R8` page tables / intermediate buffer depending on stage

## Control flow
`__pi_sme_encrypt_execute` saves the original stack, switches to a one-page stack in the decrypted work area, copies `__enc_copy` into the work area, rewrites registers for the copied routine, and indirect-calls it.

`__enc_copy` switches CR3 to the supplied page tables, toggles CR4.PGE to flush global TLBs, rewrites the PAT MSR so PA5 is write-protect, invalidates caches with `wbinvd`, and then processes the target memory in `PMD_SIZE` chunks. Each chunk is copied from the decrypted alias into an intermediate buffer and then back into the encrypted alias, thereby encrypting in place because both aliases refer to the same physical pages. The routine restores PAT and returns to the wrapper, which restores the original stack and returns.

## Dependencies
- x86 control-register/MSR semantics (`CR3`, `CR4`, `MSR_IA32_CR_PAT`).
- Page-size constants from kernel headers.
- Boot-time caller setup from AMD SME C code that provides the work area and alternate page tables.

## Integration points
- Used by the AMD SME early encryption flow in `mem_encrypt_amd.c`.
- Exists specifically so the active code path can run from a decrypted copy while the main kernel image is being re-encoded.

## Risks
- Extremely sensitive to calling convention and register setup; any mismatch with the C-side wrapper logic is fatal.
- Direct manipulation of PAT, CR3, CR4, caches, and memory aliases means even small edits can create unbootable early-boot failures.

## Test/build signals
- Validation is almost entirely runtime: successful encrypted boot and absence of early crashes during SME in-place encryption.
- Build-time signal is proper assembly/link integration of the exported symbol and local copied routine boundaries.
