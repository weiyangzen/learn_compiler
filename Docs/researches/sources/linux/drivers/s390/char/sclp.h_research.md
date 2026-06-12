# Research: sources/linux/drivers/s390/char/sclp.h

## Purpose
Defines common SCLP constants, SCCB layouts, event masks, request/register contracts, early interfaces, GDS parsing helpers, and service-call helpers.

## Important APIs/Data Structures
Key structures are `init_sccb`, `read_cpu_info_sccb`, `read_info_sccb`, `read_storage_sccb`, `gds_vector`, `gds_subvector`, `sclp_req`, and `sclp_register`. It defines event type masks, command words, request status values, facility predicates, mask accessors, `sclp_service_call()`, EBCDIC conversion helpers, and GDS vector/subvector search helpers.

## Control Flow
Headers encode how callers build SCCBs, submit `sclp_req` objects, and register event ownership through receive/send masks. `sclp_service_call()` issues the low-level `servc` instruction and maps condition codes to errno.

## Dependencies
Depends on s390 machine, SCLP ABI, EBCDIC, assembly exception table support, lists, and Linux integer types.

## Integration Points
Included by nearly all SCLP files in this subset. Early boot code uses the early prototypes; runtime drivers use request and registration APIs.

## Risks
Packed SCCB structures must match firmware layout exactly. Mask length compatibility and little helper memcpy behavior are central to interoperability. `sclp_req` lifecycle is caller-owned, so stack or heap lifetime must cover asynchronous completion.

## Test/Build Signals
Build failures reveal ABI drift in SCLP structures or missing asm definitions. Runtime validation comes from successful mask setup, event dispatch, command responses, and correct EBCDIC/GDS parsing in consumers.
