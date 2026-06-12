# Research: sources/linux/tools/lib/python/abi/abi_parser.py

## Purpose

`abi_parser.py` parses Linux `Documentation/ABI` files into structured symbol and file records, then emits text or ReST documentation, cross-reference data, duplicate warnings, and search results.

## Important APIs and Data Structures

The main class is `AbiParser`. Important attributes include `data`, `what_symbols`, `file_refs`, and `what_refs`. Key methods include `warn()`, `add_symbol()`, `_parse_line()`, `parse_readme()`, `parse_file()`, `_parse_abi()`, `parse_abi()`, `desc_txt()`, `desc_rst()`, `doc()`, `check_issues()`, and `search_symbols()`. Regex attributes define valid tags, `What:` cross-reference patterns, ABI file references, escaping, and title cleanup.

## Control Flow

Parsing recursively scans the ABI directory, skips hidden and backup-like files, creates a file-level entry, and feeds each line into a tag-oriented state machine. `What:` starts or extends a symbol record; later tags populate metadata and descriptions. Documentation output iterates sorted records, formats file and symbol sections, inserts ReST references, and yields message/file/line tuples.

## Dependencies

The module depends on `argparse.Namespace`, `logging`, `os`, `re`, `pprint`, deterministic random suffix generation, and `AbiDebug` plus `ABI_DIR` from `abi.helpers`.

## Integration Points

`abi_regex.py` subclasses `AbiParser` to add regex generation. `system_symbols.py` expects parser instances with `parse_abi()`, `get_regexes()` when subclassed, `debug`, `log`, and `re_string` behavior.

## Risks

The parser is sensitive to tag order and indentation, especially for multiline descriptions. Duplicate key handling uses a fixed random seed to stabilize generated names. Invalid tags inside descriptions are deliberately tolerated, but outside descriptions they generate warnings.

## Test and Build Signals

Useful signals include parsing README and normal ABI files without warnings, generating stable ReST anchors, resolving `Documentation/ABI/...` and `/sys/...` cross-references, warning on duplicated `What:` entries, and search output including kernel version/date/contact/users when present.
