# Research: sources/linux/tools/testing/selftests/kvm/s390/tprot.c

## Purpose
This selftest validates s390 TEST PROTECTION emulation under KVM. It verifies storage-key permission outcomes for normal pages, fetch-protected pages, page 0 translation availability, fetch-protection override, and storage-protection override.

## Important APIs/data structures
The test uses two aligned pages, `page_store_prot` and `page_fetch_prot`, and a table of `struct test` entries describing stage, address, access key, and expected `enum permission`. Guest helpers execute `sske` and `tprot`. Host stage synchronization uses `GUEST_SYNC` and macros `HOST_SYNC` and `HOST_SYNC_NO_TAP`.

## Control flow
The guest sets storage keys for the two pages, syncs stage initialization, and runs the table entries for `TEST_SIMPLE`. The host write-protects both pages with `mprotect()` so KVM must emulate TEST PROTECTION. The host then tries to allocate guest page 0, handles skip reporting if that exact allocation fails, write-protects it when available, enables CR0 fetch-protection override through sync regs, and runs the override tests. Finally it enables storage-protection override and runs the last table group.

## Dependencies
The file depends on s390 storage-key and TEST PROTECTION instructions, CR0 override bits, KVM sync-regs for CR updates, host `mprotect()`, guest page allocation at address 0, and ucall reporting.

## Integration points
It deliberately combines host page protections with guest storage keys to force KVM's TEST PROTECTION emulation path while still covering some SIE-interpreted outcomes. The run structure's synced CRs are used to update guest control state between stages.

## Risks
Tests involving address 0 are skipped if `vm_alloc()` cannot allocate guest page 0. Permission expectations encode s390 key semantics, including key 0 matching any storage key and fetch-protection override applying only to the first 2048 bytes. Incorrect host page protections would bypass the intended emulation path.

## Test/build signals
The kselftest plan size is `STAGE_END`. Passes are emitted per stage, with a possible skip for `STAGE_INIT_FETCH_PROT_OVERRIDE` if page 0 could not be allocated.
