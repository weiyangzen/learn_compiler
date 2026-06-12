# Research: sources/linux/drivers/acpi/acpica/utownerid.c

## Purpose
This file manages allocation and release of ACPICA owner IDs used to tag namespace objects created by tables or methods. Those IDs let ACPICA later tear down all objects owned by a method invocation or unloaded table.

## Important APIs/Data Structures
The two APIs are `acpi_ut_allocate_owner_id()` and `acpi_ut_release_owner_id()`. They operate on the global bitmask array `acpi_gbl_owner_id_mask[]` plus the global cursor fields `acpi_gbl_last_owner_id_index` and `acpi_gbl_next_owner_id_offset`.

## Control Flow
Allocation rejects callers that already hold a nonzero ID, acquires the cache mutex, then scans the owner-ID bitmask ring starting from the remembered cursor until it finds a clear bit. It marks that bit, updates the scan cursor, encodes the returned ID as `(bit+1) + 32*index`, and reports `AE_OWNER_ID_LIMIT` only if the full pool is exhausted. Release clears the caller's stored ID immediately, validates the old ID, acquires the same mutex, decodes the ID back into index/bit form, and clears the allocation bit if it was set.

## Dependencies
The code depends on ACPICA mutex services, bit-encoding macros like `ACPI_MUL_32`, `ACPI_DIV_32`, and `ACPI_MOD_32`, and global owner-ID bookkeeping state. It also relies on ACPICA error logging because misuse is reported but release cannot propagate errors to callers.

## Integration Points
Table loading, namespace object creation, and method execution all depend on these IDs for later cleanup. This file is therefore a lifecycle primitive for namespace ownership and unload/teardown code even though it does not itself walk the namespace.

## Risks
Owner IDs are finite and globally shared, so leaks here would eventually exhaust the 4095-ID space and break later method/table activity. The decision to zero the caller's pointer before deeper validation makes release idempotence easier for callers, but it also means misuse is only diagnosable through logs.

## Test/Build Signals
Key signals are correct wraparound scanning, refusal to allocate into a pre-populated output slot, proper exhaustion reporting, and correct error logging when releasing zero or non-allocated IDs. Stress tests that rapidly allocate/release many IDs are the most relevant validation for this file.
