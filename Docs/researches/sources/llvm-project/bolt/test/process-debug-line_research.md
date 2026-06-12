# Research: sources/llvm-project/bolt/test/process-debug-line

## Purpose
This shell/awk utility normalizes `llvm-dwarfdump --debug-line` output into stable rows for FileCheck-based tests.

## Important APIs and Data Structures
The main data structures are awk variables `cu_count`, `current_cu_file`, and `current_file_names`. It emits rows in the form `CU_FILE LINE COLUMN FILE_NAME [additional_info]`.

## Control Flow
The script validates it received one file argument, checks file existence, then awk-parses `debug_line[...]` sections, `file_names[...]` entries, and line-table rows. It strips addresses and reduces paths to basenames.

## Dependencies
It depends on POSIX shell, awk, and the textual format of `llvm-dwarfdump --debug-line`.

## Integration Points
It is registered as a BOLT lit tool and lets debug-line tests compare semantic line-table content without address instability.

## Risks
The parser is format-sensitive and keeps only 100 file-name slots. Changes in dwarfdump output layout or file-name formatting can break normalization.

## Test/Build Signals
Signals are successful script exit and deterministic normalized rows consumed by FileCheck. Missing or wrong arguments produce explicit errors.
