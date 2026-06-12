# Research: sources/linux/drivers/acpi/acpica/acutils.h

## Purpose
`acutils.h` is the broad utility interface for ACPICA. It aggregates subsystem-wide helper APIs for strings, checksums, object copying, reference counting, debug tracing, buffer validation, mutexes, caches, package walking, resource walking, predefined-name support, and many other cross-cutting tasks.

## Important APIs/Data Structures
- Callback typedefs `acpi_walk_aml_callback` and `acpi_pkg_callback` define generic hooks for AML resource walking and package-tree walking.
- `struct acpi_pkg_info` tracks free space, object space, and package counts during external-object/package construction.
- Global decode-string arrays like `acpi_gbl_bm_decode[]`, `acpi_gbl_mem_decode[]`, and related arrays support debugger/disassembler rendering.
- Predefined-name helpers include `acpi_ut_get_next_predefined_method`, `acpi_ut_match_predefined_method`, and `acpi_ut_get_expected_return_types`.
- Resource helpers include `acpi_ut_walk_aml_resources`, `acpi_ut_validate_resource`, `acpi_ut_get_descriptor_length`, `acpi_ut_get_resource_length`, `acpi_ut_get_resource_type`, and `acpi_ut_get_resource_end_tag`.
- Evaluation helpers include `acpi_ut_evaluate_object`, `acpi_ut_evaluate_numeric_object`, `acpi_ut_execute_STA`, `acpi_ut_execute_power_methods`, and the `_HID`/`_UID`/`_CID`/`_CLS` executors.
- Memory/object support includes allocation tracking, object creation, reference updates, cache management, and internal/external object copy helpers.
- Debug interfaces include `acpi_ut_trace*`, `acpi_ut_exit*`, buffer dump functions, and report helpers.

## Control Flow
- This header does not define one coherent algorithm; it exposes reusable primitives that higher-level ACPICA subsystems compose.
- Several clusters imply common execution patterns:
  - evaluation helpers resolve or execute namespace objects and return normalized numeric/string/ID data;
  - copy helpers translate between internal operand objects and external `union acpi_object` buffers;
  - resource walkers iterate AML descriptors through a callback interface;
  - predefined-name helpers walk the compact tables declared elsewhere.
- The redirection macros `ACPI_MSG_REDIRECT_BEGIN` and `ACPI_MSG_REDIRECT_END` alter output flow in compiler builds so diagnostics go to `stderr` instead of generated files.

## Dependencies
- Depends on nearly every core ACPICA type family: namespace nodes, operand objects, walk states, tables, buffers, locks, memory lists, and exception metadata.
- Exposes arrays and utilities only when debug/disassembler/compiler configuration macros are enabled.
- Ties directly to `acpredef.h` consumers through predefined-name helper prototypes and to resource code through AML-resource walker helpers.

## Integration Points
- Most ACPICA subsystems include this header: namespace evaluation, interpreter, table manager, debugger, compiler/disassembler helpers, and resource manager.
- Debugger modules use the string helpers, dump helpers, exception formatting/report helpers, predefined-name helpers, and resource walkers declared here.
- Resource conversion code depends on the descriptor-length/type helpers to iterate raw AML safely.

## Risks
- The header is very broad, so interface churn here creates large recompile and regression surfaces.
- Configuration-driven visibility means behavior differs materially between kernel, debugger, compiler, and application builds.
- Utility APIs that operate on opaque internal objects are correctness-critical; misuse can create silent leaks, reference-count bugs, or malformed external objects.

## Test/Build Signals
- The many `#ifdef` sections are the clearest build signal. Debug, disassembler, compiler, and application builds each exercise different subsets.
- The presence of paired conversion/copy APIs and numerous validation helpers suggests that round-trip object conversion and defensive validation are major correctness expectations.
- There are no local tests in the header, so confidence comes from broad subsystem compilation and runtime paths that consume these helpers.
