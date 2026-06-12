# Research: sources/linux/drivers/acpi/acpica/exnames.c

## Purpose
`exnames.c` parses AML namestring encodings into allocated C strings for the interpreter. It understands root and parent prefixes, dual-name and multi-name prefixes, null names, and plain name segments, while enforcing AML name-segment validity rules.

## Important APIs and data structures
- `acpi_ex_get_name_string()`: public entry point.
- Internal helpers: `acpi_ex_allocate_name_string()`, `acpi_ex_name_segment()`.
- Uses AML prefix constants from `amlcode.h`: `AML_ROOT_PREFIX`, `AML_PARENT_PREFIX`, `AML_DUAL_NAME_PREFIX`, `AML_MULTI_NAME_PREFIX`, plus `ACPI_NAMESEG_SIZE`.

## Control flow
`acpi_ex_allocate_name_string()` computes a worst-case buffer size based on prefix count and number of 4-byte segments, allocates it, emits any root (`\`) or parent (`^`) prefixes, emits dual-name or multi-name prefix bytes if needed, and null-terminates the string so later segment appends can use `strcat()`.

`acpi_ex_name_segment()` reads up to four valid AML name characters from the input stream. It rejects leading digits immediately, returns `AE_CTRL_PENDING` when the first byte does not begin a name at all, and returns `AE_AML_BAD_NAME` when a segment begins correctly but is shorter than four valid characters. On success it appends exactly four characters to the caller’s accumulating string.

`acpi_ex_get_name_string()` handles two broad cases:
- field-unit-related names (`REGION_FIELD`, `BANK_FIELD`, `INDEX_FIELD`) are not allowed to use root/parent prefixes and are parsed as a single segment,
- all other names may begin with root or multiple parent prefixes, followed by a dual-name prefix, multi-name prefix with segment count, null name, or a single segment.

It tracks whether any prefix was seen. If parsing later stops with `AE_CTRL_PENDING` after a prefix, the function upgrades that to `AE_AML_BAD_NAME` because a prefixed path must include real segments. On success it returns both the allocated string and the AML byte length consumed.

## Dependencies
- AML encoding constants from `amlcode.h`.
- ACPICA utility validation via `acpi_ut_valid_name_char()`.
- ACPICA allocation and error-reporting macros.

## Integration points
- Used during AML parse/load/execute flows when namestring operands need to be materialized.
- Field-related executor code depends on the stricter no-prefix behavior for field-unit names.
- The resulting strings feed namespace lookup and object creation elsewhere in ACPICA.

## Risks
- The allocation size is intentionally a little generous; callers own and must free the returned buffer.
- `AE_CTRL_PENDING` is used as an internal parsing signal and then conditionally remapped to `AE_AML_BAD_NAME`, so callers should consume only the public contract.
- Leading digits and short partial name segments are treated as syntax errors, which is important for malformed AML handling.

## Test/build signals
- Useful signals include correct consumed-length accounting, correct rendering of root/parent/dual/multi names, successful null-name handling, and explicit rejection of malformed names with leading digits or truncated segments.
