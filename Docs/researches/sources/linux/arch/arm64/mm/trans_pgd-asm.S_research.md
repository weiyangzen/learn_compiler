# Research: sources/linux/arch/arm64/mm/trans_pgd-asm.S

## Purpose
This file defines a tiny EL2 vector table used during transitional page-table workflows such as hibernate restore and kexec. It provides only the synchronous EL1 entry behavior needed to service specific HVC requests while all other vectors intentionally self-loop as invalid traps.

## Important APIs/Data Structures
- `trans_pgd_stub_vectors` is the exported vector table blob copied by `trans_pgd.c`.
- `invalid_vector` emits looping stubs for unsupported exception classes.
- `el1_sync_vector` handles `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, and unexpected arguments.
- `__trans_pgd_stub_vectors_end` marks the vector-table size boundary.

## Control Flow
- The copied vector table is entered at EL2.
- Most exception classes branch to themselves forever via `invalid_vector`.
- The EL1 synchronous vector checks `x0`:
  1. `HVC_SET_VECTORS`: install `VBAR_EL2` from `x1`, return success.
  2. `HVC_SOFT_RESTART`: shuffle arguments and branch to the restart target.
  3. otherwise return `HVC_STUB_ERR`.
- A final `.org` assertion ensures the vector table still fits within 2 KiB.

## Dependencies
- ARM64 linkage/assembler macros and KVM HVC constants from `<asm/kvm_asm.h>`.

## Integration Points
- `trans_pgd_copy_el2_vectors()` in `trans_pgd.c` copies this blob into transition-safe memory and flushes caches so firmware/hypervisor calls can use it after normal mappings may be overwritten.

## Risks
- This is intentionally tiny and specialized; adding unsupported exception handling without understanding the transition environment could hide real faults.
- The HVC calling convention is implicit in register usage, so mismatches with callers are high risk.

## Test/Build Signals
- The 2 KiB `.org` size check is the strongest build-time signal.
- Runtime failure for wrong HVC arguments returns `HVC_STUB_ERR`; all other unexpected exceptions hang in self-branches.
