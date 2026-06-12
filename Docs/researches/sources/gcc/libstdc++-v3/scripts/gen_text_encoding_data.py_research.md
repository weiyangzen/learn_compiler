# Research: sources/gcc/libstdc++-v3/scripts/gen_text_encoding_data.py

## Purpose
Generates the checked-in `bits/text_encoding-data.h` table used by libstdc++'s `std::text_encoding` support from the IANA character set CSV. The script converts registry rows into a sorted initializer list keyed by MIB enum values and emits a fast-path macro for the UTF-8 entry.

## Important APIs/data structures
- `csv.reader` parses the downloaded IANA CSV.
- `charsets: dict[int, list[str]]` stores one primary name plus aliases per MIB.
- `extra_aliases = {3: ["ASCII"]}` injects a libstdc++ extension for US-ASCII.
- Output macros `_GLIBCXX_TEXT_ENCODING_UTF8_OFFSET` and `_GLIBCXX_GET_ENCODING_DATA` gate the generated header's use.

## Control flow
- Validates exactly one positional argument and exits with usage on mismatch.
- Prints a full generated-header prologue before reading input, so the script acts as a code generator to stdout.
- Reads each CSV row, rejects duplicate `mibEnum` values, normalizes aliases so the primary name appears first, and records the list by MIB.
- Removes MIB 33 and 34 (`NATS-DANO` and `NATS-DANO-ADD`) to match the C++ standard's exclusions.
- Iterates MIBs in sorted order, emits each `{ mib, "name" }` initializer, records the offset of the `UTF-8` primary entry, appends any extra aliases, and finally undefines `_GLIBCXX_GET_ENCODING_DATA`.

## Dependencies
- Python standard library only: `sys`, `csv`, `os`.
- Depends on the external IANA `character-sets-1.csv` file having the expected column layout.

## Integration points
- Intended output path is `include/bits/text_encoding-data.h`.
- The generated macro contract is consumed by `<text_encoding>` internals; leaving `_GLIBCXX_GET_ENCODING_DATA` defined would make the output intentionally unusable.
- The `UTF-8` offset macro is an optimization hook for library runtime lookup.

## Risks
- Hard-coded CSV column indexes mean format drift in IANA data will silently break semantics or raise exceptions.
- Duplicate MIB detection is strict; upstream data anomalies stop generation entirely.
- The script assumes alias strings are whitespace-separated and that UTF-8 appears as the primary name, not just an alias.

## Test/build signals
- No direct build rule is present in the listed makefiles; this is a manual maintenance generator.
- The strongest validation signal is successful regeneration of `bits/text_encoding-data.h` followed by a libstdc++ rebuild that exercises `<text_encoding>` consumers.
