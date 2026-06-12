# Research: sources/linux/drivers/acpi/acpica/dbexec.c

## Purpose
`dbexec.c` is the AML debugger's method-execution engine. It converts debugger arguments into ACPI objects, prepares fully qualified method paths, invokes `acpi_evaluate_object`, reports return objects, tracks outstanding allocations in debug builds, and supports both single background execution and multi-threaded stress execution.

## Important APIs/Data Structures
- Static global `acpi_gbl_db_method_info` holds the current execution context reused across debugger commands.
- `acpi_db_execute` is the main entry point for `EVALUATE`, `EXECUTE`, `DEBUG`, and `ALL`.
- Internal helpers `acpi_db_execute_method`, `acpi_db_execute_setup`, `acpi_db_execution_walk`, `acpi_db_method_thread`, and `acpi_db_single_execution_thread` implement concrete execution flows.
- `acpi_db_delete_objects` recursively frees debugger-created buffer/package arguments after method evaluation.
- In allocation-tracking builds, `acpi_db_get_cache_info` and `acpi_db_get_outstanding_allocations` estimate debugger-visible allocation deltas.
- Threaded execution APIs `acpi_db_create_execution_thread` and `acpi_db_create_execution_threads` populate shared method-info state and coordinate worker threads using semaphores.

## Control Flow
- `acpi_db_execute` first blocks nested debugger execution by checking `acpi_gbl_method_executing`.
- It then handles special modes:
  - `*` walks every zero-argument method via `acpi_walk_namespace`;
  - `PREDEF` triggers predefined-name evaluation;
  - `EX_ALL` runs name-segment-wide evaluation.
- Normal execution zeroes the method-info struct, uppercases the name, stores args/types/flags, calls `acpi_db_execute_setup` to construct a pathname and configure output routing, resolves the handle, then calls `acpi_db_execute_method`.
- `acpi_db_execute_method` converts each token into a `union acpi_object`, sets up the return buffer, toggles `acpi_gbl_method_executing`, calls `acpi_evaluate_object`, handles abort/overflow cases, and always frees converted argument objects.
- Background/multi-threaded modes reuse the same evaluation primitive but wrap it in OS-executed threads plus semaphore coordination.

## Dependencies
- Includes `accommon.h`, `acdebug.h`, and `acnamesp.h`.
- Depends heavily on `dbconvert.c` for argument conversion, ACPICA evaluation APIs for execution, and debugger globals for scope/output/single-step state.
- Multi-threaded execution depends on ACPICA OS services for threads, semaphores, sleep, and thread IDs.

## Integration Points
- `dbinput.c` dispatches `EVALUATE`, `EXECUTE`, `DEBUG`, `BACKGROUND`, and `THREADS` to this module.
- Return-object dumping hands off to debugger object-display helpers, including `_PLD` special handling.
- Allocation reporting integrates with ACPICA's internal memory/cache tracking in debug builds.

## Risks
- The module mutates many global debugger flags (`acpi_gbl_method_executing`, `acpi_gbl_cm_single_step`, output destination), so reentrancy is intentionally restricted.
- Threaded stress mode shares a common method-info template and relies on semaphore discipline to avoid argument corruption.
- Argument conversion allocates heap memory for buffers/packages; cleanup correctness is essential on all failure paths.
- Buffer-overflow handling around the fixed debugger buffer is diagnostic rather than preventive once `acpi_evaluate_object` has already reported `AE_BUFFER_OVERFLOW`.

## Test/Build Signals
- `#ifdef ACPI_DEBUG_OUTPUT` gates allocation-tracking output, so debug builds expose extra leak/regression signals.
- The code explicitly sleeps after execution to allow async handlers to complete, which signals that evaluation tests may involve notify/event side effects.
- Threaded execution paths are effectively built-in stress tools for concurrency, argument passing, and repeated method invocation.
