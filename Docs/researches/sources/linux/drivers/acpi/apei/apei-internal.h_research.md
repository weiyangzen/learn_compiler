# Research: sources/linux/drivers/acpi/apei/apei-internal.h

## Purpose
This header defines the internal execution and resource-management contracts shared across Linux APEI source files. It is the central declaration point for the ERST/EINJ action interpreter context, generic-address helpers, resource containers, debugfs access, `_OSC` setup, and EINJ/CXL support hooks.

## Important APIs/Data Structures
The main data structures are `struct apei_exec_ins_type`, `struct apei_exec_context`, and `struct apei_resources`. Important declarations include `apei_exec_ctx_init()`, `__apei_exec_run()`, `apei_exec_run()`, `apei_exec_run_optional()`, GAR helpers such as `apei_map_generic_address()`, `apei_read()`, and `apei_write()`, resource helpers such as `apei_resources_init()`, `apei_resources_request()`, and `apei_exec_collect_resources()`, plus `cper_estatus_len()`, `apei_osc_setup()`, and EINJ-related prototypes and CXL error-type bit definitions.

## Control Flow
As a header, it does not execute logic, but its inline helpers express intended control patterns: callers initialize an execution context, set input/output through the inline accessors, and invoke either required or optional action execution. Resource users start with `apei_resources_init()` and then add, request, release, or subtract resources through the declared functions.

## Dependencies
The header depends on Linux ACPI type definitions and on downstream source files that provide the declared implementations. Its CXL fallback `#define` block exists only if the ACPI-provided constants are absent, which protects consumers from header-version skew.

## Integration Points
Every APEI implementation file that needs the interpreter or resource subsystem includes this header, making it the stable internal ABI within the `drivers/acpi/apei` subtree. The inline `cper_estatus_len()` helper is especially relevant to BERT/GHES-style code that needs to walk CPER generic status blocks.

## Risks
Because this header defines shared internal contracts, mismatches between declarations and implementation would ripple across several APEI components at compile or runtime. The inline helpers are small, but their semantics around optional action execution and CPER length calculation must stay aligned with the underlying implementations and spec expectations.

## Test/Build Signals
The strongest signals are successful compilation of all APEI translation units against these declarations and correct linking of the referenced helper functions. Runtime validation indirectly comes from ERST/EINJ/BERT/GHES paths that depend on `apei_exec_context`, `apei_resources`, and `cper_estatus_len()` behaving consistently.
