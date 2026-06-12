# Research: sources/linux/drivers/acpi/acpica/utdelete.c

## Purpose
`utdelete.c` owns internal object teardown and reference-count propagation. It ensures that when ACPICA objects lose their final references, both their payload storage and any linked subobjects or OS resources are released correctly.

## Important APIs/data structures
- Destruction core: `acpi_ut_delete_internal_obj()`.
- Public reference API: `acpi_ut_add_reference()` and `acpi_ut_remove_reference()`.
- Recursive/nonrecursive propagation: `acpi_ut_update_object_reference()` plus local helper `acpi_ut_update_ref_count()`.
- Bulk cleanup: `acpi_ut_delete_internal_object_list()`.
- It manipulates `union acpi_operand_object`, namespace secondary objects, notify lists, address-handler region lists, and the global reference-count spinlock `acpi_gbl_reference_count_lock`.

## Control flow
Deletion is type-specific. `acpi_ut_delete_internal_obj()` switches on `object->common.type` and frees payload buffers, package element arrays, device GPE blocks, notify handlers, mutexes/semaphores, region secondary objects and handler linkage, PCC buffers, buffer/bank field extras, and address-handler context mutexes. After payload cleanup it deletes the descriptor itself.

Reference management is split in two layers. `acpi_ut_update_ref_count()` performs the atomic increment/decrement under `acpi_gbl_reference_count_lock` and triggers final deletion when the count reaches zero. `acpi_ut_update_object_reference()` walks complex object graphs and updates all subobject references before adjusting the main object. Packages are traversed iteratively with a pushed state list to avoid recursive stack growth for complex nested objects.

## Dependencies
- Includes `acinterp.h`, `acnamesp.h`, and `acevents.h`.
- Calls event and interpreter helpers such as `acpi_ev_delete_gpe_block()` and `acpi_ex_unlink_mutex()`.
- Uses namespace-secondary-object accessors and address-range removal from `utaddress.c`.
- Depends on generic-state stack helpers for nonrecursive package traversal.

## Integration points
This file is core lifetime infrastructure for nearly every ACPICA object path. Object creation, namespace attachment, method returns, package copying, and region teardown all eventually route through these reference and deletion rules.

## Risks
- The number of object-type-specific branches is large, so missing a new subtype or misunderstanding ownership can cause leaks or double-frees.
- Reference-count warnings are nonfatal. They help catch misuse but do not prevent continued operation after underflow/overflow symptoms.
- Region teardown walks linked lists and explicitly detects circular corruption, which indicates the code expects malformed internal state to be possible.
- `acpi_ut_remove_reference()` ignores namespace-node descriptors by design, so callers must know whether they hold nodes or operand objects.

## Test/build signals
There are no tests in the file. Runtime signals are rich: allocation/deallocation debug prints, warnings for zero-before-increment or zero-on-decrement, large-reference-count warnings, and exceptions when package-state allocation for refcount propagation fails.
