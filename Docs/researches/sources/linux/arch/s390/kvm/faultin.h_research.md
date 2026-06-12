# Research: sources/linux/arch/s390/kvm/faultin.h

## Purpose
`faultin.h` exposes the small s390 KVM fault-in API used by access, intercept, and shadow-management code. It wraps the main fault path with convenience helpers for single pages, multi-page batches, and direct reads from freshly pinned guest pages.

## Important APIs/Data Structures
- Declarations: `kvm_s390_faultin_gfn()` and `kvm_s390_get_guest_page()`.
- `kvm_s390_faultin_gfn_simple()` builds a minimal `struct guest_fault` for one GFN and delegates to the main fault path.
- `kvm_s390_get_guest_page_and_read_gpa()` pins a page and reads an `unsigned long` directly from the resolved PFN.
- Batch helpers: `kvm_s390_release_multiple()`, `kvm_s390_multiple_faults_need_retry()`, and `kvm_s390_get_guest_pages()`.
- Array convenience macros wrap the batch helpers for fixed-size arrays.

## Control Flow
- The header mostly standardizes common call patterns around `struct guest_fault`.
- Simple callers use `kvm_s390_faultin_gfn_simple()` instead of constructing a `guest_fault` manually.
- Shadow and table-walk code uses `kvm_s390_get_guest_pages()` to pin several guest table pages, then uses the retry helpers to validate the batch against `mmu_invalidate_seq`.
- Cleanup paths funnel through `kvm_s390_release_multiple()` so all pages are released consistently after success or failure.

## Dependencies
- Core KVM types from `linux/kvm_host.h`.
- `dat.h` for `struct guest_fault`, GFN/GPA helpers, and release/retry primitives.
- The implementations live in `faultin.c`.

## Integration Points
- `gaccess.c` uses the batch helpers when pinning guest DAT tables for shadow faults.
- `intercept.c` uses the simple wrapper when partial execution needs pages faulted in before retrying an instruction.
- `gmap.c` uses the array retry/release macros while protecting top-level guest ASCE tables for shadow creation.

## Risks
- `kvm_s390_get_guest_page_and_read_gpa()` reads directly from a mapped PFN; callers must still release the pinned page through the normal release helpers.
- The batch retry helpers only check `guest_fault.valid` entries, so callers must set that field correctly.
- These wrappers hide some complexity, but they do not relax the `srcu`, invalidate-sequence, or page-release requirements imposed by `faultin.c`.

## Test/Build Signals
- The header is intentionally thin, so its main build signal is successful inclusion by `gaccess.c`, `gmap.c`, and `intercept.c`.
- There are no tests here; correctness depends on the underlying `faultin.c` behavior plus disciplined use of the inline helpers.
