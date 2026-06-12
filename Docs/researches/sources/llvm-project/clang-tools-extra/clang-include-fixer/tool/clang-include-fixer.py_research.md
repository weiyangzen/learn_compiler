# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/tool/clang-include-fixer.py

## Purpose
This Python script provides Vim integration for clang-include-fixer using the current unsaved buffer as stdin.

## Important APIs and Data Structures
It uses Vim's Python API, `subprocess.Popen`, `json`, `difflib.SequenceMatcher`, `argparse`, and regex-based symbol extraction. Vim globals configure binary path, candidate count, pagination increment, jump behavior, and query mode.

## Control Flow
The script reads the current buffer, invokes the binary with `-stdin` and either `-output-headers` or `-query-symbol`, parses JSON, deduplicates headers, prompts the user if needed, and reinvokes the binary with `-insert-header=<json>`. It applies returned text by diffing old and new buffers and optionally jumps to the inserted include.

## Dependencies
It depends on Vim's embedded Python module and a working `clang-include-fixer` executable.

## Integration Points
It consumes the same JSON context contract as the Emacs integration and sends selected `HeaderInfos` back to the C++ tool's insert-header mode.

## Risks
The script imports `sys` implicitly but does not list it, while `execute` and error printing reference `sys.platform` and `sys.stderr`. Return codes are not checked separately from stderr. Buffer diffing assumes line-oriented changes.

## Test/Build Signals
Manual Vim tests should cover query mode, multiple candidate selection, invalid selection retry, header insertion, Windows startupinfo behavior, and unsaved buffer content.
