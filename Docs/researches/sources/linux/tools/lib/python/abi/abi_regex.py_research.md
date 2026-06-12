# Research: sources/linux/tools/lib/python/abi/abi_regex.py

## Purpose

`abi_regex.py` extends ABI parsing with conversion of documented `What:` paths into grouped regular expressions. The result supports faster matching of real sysfs nodes against documented ABI patterns.

## Important APIs and Data Structures

The main class is `AbiRegex(AbiParser)`. Important constants include `escape_symbols`, `leave_others`, `re_whats`, `re_has_num`, `re_symbol_name`, and `skip_names`. Key methods are `regex_append()`, `get_regexes()`, `__init__()`, and `parse_abi()`. Runtime state includes `regex_group`, `search_string`, and optional compiled `re_string`.

## Control Flow

After normal ABI parsing, `parse_abi()` initializes the regex group dictionary, iterates sorted symbol records, skips file records and non-`/sys` entries, applies the ordered transformation list to each `What:` string, stores the regex on the record, and groups compiled regexes by a searchable path component. `get_regexes()` later derives candidate groups from the queried path plus the fallback group.

## Dependencies

The module depends on Python `re`, `sys`, `pprint`, `AbiParser`, and `AbiDebug`. It relies on `AbiParser.data` containing parsed symbol entries.

## Integration Points

`SystemSymbols.check_file()` calls `abi.get_regexes()` to match sysfs file names against documented patterns. Debug flags from `AbiDebug` control regex dumps, subgroup maps, dictionaries, and size summaries.

## Risks

Path-to-regex conversion is heuristic and order-dependent. Bad transformations can create invalid regexes or overbroad matches. Grouping improves search speed but depends on choosing a stable non-wildcard path segment; unresolved cases fall into the larger `others` group.

## Test and Build Signals

Signals include successful conversion of `/sys` ABI entries, no `re.PatternError` for generated patterns, subgroup maps with bounded sizes, matching documented wildcard paths, and useful warnings for ignored invalid regexes.
