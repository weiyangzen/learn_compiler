# Research: sources/linux/drivers/acpi/acpica/utstate.c

## Purpose
This file provides allocation and stack operations for ACPICA generic state objects used during method execution, package walking, reference updates, and AML control-flow handling. It is a small but central lifecycle helper for interpreter state.

## Important APIs/Data Structures
The important APIs are `acpi_ut_push_generic_state()`, `acpi_ut_pop_generic_state()`, `acpi_ut_create_generic_state()`, `acpi_ut_create_thread_state()`, `acpi_ut_create_update_state()`, `acpi_ut_create_pkg_state()`, `acpi_ut_create_control_state()`, and `acpi_ut_delete_generic_state()`. All of them operate on `union acpi_generic_state` or typed views of that union such as thread, update, package, and control states.

## Control Flow
Stack manipulation is simple linked-list push/pop on the `common.next` field. State creation acquires a descriptor from the global state cache, stamps the descriptor type, then fills the subtype-specific fields such as thread ID, update action/object, package source/destination/index, or control-state execution mode; deletion returns the state object to the cache and ignores null inputs.

## Dependencies
This code depends on the ACPICA state cache, OSL object-cache primitives, and thread-ID lookup. It also relies on descriptor-type constants that distinguish plain cached states from thread/update/package/control variants.

## Integration Points
Package traversal in `utmisc`, object/reference maintenance, and AML interpreter execution all consume these state objects. Because many higher-level algorithms are written iteratively using explicit state stacks, this file is effectively shared infrastructure for several ACPICA subsystems.

## Risks
The file is small, but any descriptor-type mismatch or stale cached contents would corrupt unrelated interpreter flows. `acpi_ut_create_thread_state()` also explicitly guards against a zero thread ID because other ACPICA logic assumes zero is not a valid live owner.

## Test/Build Signals
Good validation includes push/pop ordering, correct subtype initialization, safe deletion of null states, and cache reuse across repeated creation/destruction. Interpreter and package-walk tests indirectly exercise this file heavily because they depend on correct explicit state-stack behavior.
