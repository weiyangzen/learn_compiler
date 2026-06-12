# Research: sources/linux/drivers/acpi/acpica/psutils.c

## Purpose
`psutils.c` contains parser-specific object allocation and lightweight utility helpers. It creates the root scope op, initializes parse objects, chooses the correct cached parse-op storage layout, frees ops back to the right cache, and exposes a few name/character helpers used during parsing.

## Important APIs/Data Structures
- `acpi_ps_create_scope_op()` allocates the synthetic root `Scope` parse object and seeds its name to `ACPI_ROOT_NAME`.
- `acpi_ps_init_op()` fills descriptor type and AML opcode fields, and in disassembler builds copies a printable opcode name into the parse object.
- `acpi_ps_alloc_op()` selects between generic, deferred/named, and bytelist parse-op layouts and allocates from either `acpi_gbl_ps_node_cache` or `acpi_gbl_ps_node_ext_cache`.
- `acpi_ps_free_op()` returns parse objects to the correct cache.
- `acpi_ps_is_leading_char()`, `acpi_ps_get_name()`, and `acpi_ps_set_name()` are tiny parser helpers for namestring handling and named parse objects.

## Control Flow
- Allocation starts by querying opcode metadata to choose flags such as `ACPI_PARSEOP_GENERIC`, `ACPI_PARSEOP_DEFERRED`, `ACPI_PARSEOP_NAMED_OBJECT`, or `ACPI_PARSEOP_BYTELIST`.
- After acquiring an object from the appropriate cache, the code initializes common fields, records the AML pointer, clears comment fields, optionally updates `acpi_gbl_current_scope`, and transfers captured comments in ASL/disassembler-oriented builds.
- Freeing reverses the process by clearing comments and releasing the object back to the matching cache based on its flags.

## Dependencies
- Depends on opcode metadata from `psopinfo.c` and parser/disassembler globals declared in ACPICA common/parser headers.
- Uses ACPICA object-cache services via `acpi_os_acquire_object()` and `acpi_os_release_object()`.
- Includes `acconvert.h` because comment/cv metadata is part of some parser build modes.

## Integration Points
- Every parse object created by `psobject.c`, `psargs.c`, and related parser modules passes through these alloc/free helpers.
- The flag choice here determines which parse-object fields are safe to access later, so it is foundational to the entire parser tree representation.
- ASL/disassembler comment capture flows also depend on the side effects in this file.

## Risks
- Wrong parse-op flag classification will allocate the wrong object size and can lead to out-of-bounds field access later.
- Cache discipline matters: objects must be returned to the same cache family they came from.
- The file mutates parser-global state such as `acpi_gbl_current_scope` and captured comments, so incorrect reuse across build modes can produce surprising side effects.

## Test/Build Signals
- The split between generic and extended parse-op caches is a clear performance signal for parser hot paths.
- `ACPI_DISASM_ONLY_MEMBERS` and comment-transfer hooks show that build configuration materially changes parse-object payload.
- There are no direct tests; memory corruption or parser-structure bugs elsewhere often trace back to allocation/classification mistakes here.
