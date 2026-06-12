# Research: sources/linux/tools/lib/symbol/kallsyms.c

## Purpose
Parses `/proc/kallsyms`-style symbol files and maps kallsyms symbol classes to ELF-like type information.

## Important APIs/Data Structures
Exports `kallsyms2elf_type()`, `kallsyms__is_function()`, and `kallsyms__parse()`. Internal `read_to_eol()` skips malformed lines. `kallsyms__parse()` invokes a caller-supplied `process_symbol(arg, name, type, start)` callback.

## Control Flow
The parser opens the file, initializes `struct io`, then loops until EOF. It reads a hex address, symbol type, and symbol name up to `KSYM_NAME_LEN`, skipping malformed lines. Callback nonzero return stops parsing and becomes the function result.

## Dependencies
Includes `symbol/kallsyms.h`, `api/io.h`, libc file headers, and uses `io__get_hex()`, `io__get_char()`, `open()`, and `close()`.

## Integration Points
Perf and related tools can use this to ingest kernel symbol tables for address/name resolution.

## Risks
Symbol names longer than the fixed buffer are truncated at buffer size and parsing then continues from the next line only if newline was consumed. File open failure returns `-1` without errno detail. Callback owns semantic validation.

## Test/Build Signals
Test valid kallsyms lines, malformed lines, long names, callback early stop, missing file, upper/lowercase type mapping, and weak/function classification.
