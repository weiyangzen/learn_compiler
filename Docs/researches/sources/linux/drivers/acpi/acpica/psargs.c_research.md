# Research: sources/linux/drivers/acpi/acpica/psargs.c

## Purpose
`psargs.c` is the AML parser’s argument-decoding module. It advances the AML byte stream, decodes package lengths and namestrings, recognizes method-call namepaths, constructs parse objects for literal and complex arguments, and parses field-element bodies for `Field`, `IndexField`, and `BankField` families.

## Important APIs/Data Structures
- `acpi_ps_get_next_package_end()` and its private helper `acpi_ps_get_next_package_length()` decode AML package-length encodings.
- `acpi_ps_get_next_namestring()` and `acpi_ps_get_next_namepath()` parse raw AML names and optionally transform them into method-call parse objects after namespace lookup.
- `acpi_ps_get_next_simple_arg()` decodes literal argument forms such as integers, strings, and raw namestrings.
- `acpi_ps_get_next_field()` parses field-list entries and creates field-related parse objects, including named fields and byte lists.
- `acpi_ps_get_next_arg()` is the main dispatch routine that decides how to parse the next argument based on the current argument type.

## Control Flow
- Package parsing consumes 1 to 4 bytes of AML length encoding and returns the endpoint pointer so callers can bound nested parsing.
- Namepath parsing reads the raw namestring, seeds an `AML_INT_NAMEPATH_OP`, looks the name up in the current namespace scope, and upgrades it to `AML_INT_METHODCALL_OP` when AML grammar and namespace type indicate a method invocation.
- Field parsing iterates over sub-encodings inside a field package, creates per-entry parse ops, attaches subsidiary namepath or bytelist operands when required, and returns a linked list of field elements.
- `acpi_ps_get_next_arg()` dispatches among simple args, package-length-bounded byte lists, field lists, namepaths, targets, and supernames while preserving cleanup paths for partially built parse objects.

## Dependencies
- Includes `acparser.h`, `amlcode.h`, `acnamesp.h`, `acdispat.h`, and `acconvert.h`.
- Depends on parser object allocators/helpers from `psutils.c` and tree helpers from `pstree.c`.
- Uses namespace lookup (`acpi_ns_lookup()`), attached object access for methods, and dispatcher error translation via `acpi_ds_method_error()`.

## Integration Points
- This file is called directly by the main parse loop and object-creation logic whenever an opcode’s argument template says more AML must be decoded.
- Method-call recognition connects parser grammar to live namespace state, which is essential for correct parsing of control-method invocations.
- Field-list parsing feeds later namespace and interpreter stages that create operation regions and field units.

## Risks
- AML pointer arithmetic is dense and stateful; an off-by-one in namestring or package parsing can desynchronize the rest of the parse.
- Method-call detection depends on current namespace visibility, so wrong scope state can change the parse tree shape.
- Field-list parsing has multiple allocation sites and linked-list cleanup paths, which makes partial-failure handling easy to get wrong.
- The file handles many AML grammar cases centrally, so malformed firmware can stress uncommon branches.

## Test/Build Signals
- Extensive `ACPI_FUNCTION_TRACE` and `ACPI_DEBUG_PRINT` calls make parser argument decoding observable under debug builds.
- Inclusion of `acdispat.h` and `acnamesp.h` is a strong signal that this parser stage is not purely syntactic; it already depends on dispatcher and namespace semantics.
- No standalone tests are embedded; correctness is usually validated through end-to-end AML parse and execution behavior.
