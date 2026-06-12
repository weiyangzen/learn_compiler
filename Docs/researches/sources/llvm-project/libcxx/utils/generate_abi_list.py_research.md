# Research: sources/llvm-project/libcxx/utils/generate_abi_list.py

## Purpose

This executable Python script extracts exported libc++ standard-library symbols from a shared library and writes a sorted textual ABI symbol list. The output is intended for ABI tracking and comparison workflows.

The script is intentionally small: it delegates symbol extraction and filtering to the `libcxx.sym_check` package, formats each surviving symbol dictionary with `pprint.pformat`, sorts the formatted lines, and writes them to stdout or a requested output file.

## Important APIs and Data Structures

- `OutputFile(file)` is an `argparse` converter. If given an existing `io.IOBase`, it returns it unchanged. If given a string path, it opens the path for writing with `newline="\n"`.
- `main(argv)` parses command-line arguments, extracts symbols, filters to standard-library symbols, formats the results, and writes output.
- `libcxx.sym_check.extract.extract_symbols(args.library)` returns raw symbol metadata for the library.
- `libcxx.sym_check.util.filter_stdlib_symbols(symbols)` filters those symbols and returns a tuple; this script uses only the filtered symbol list.

The main data structure is the list of symbol objects/dictionaries returned by `extract_symbols` and accepted by `filter_stdlib_symbols`. The script treats each symbol as printable Python data rather than defining its own schema.

## Control Flow

Execution starts at `main(sys.argv[1:])`. The parser requires one positional `library` path and accepts `-o`/`--output`, defaulting to `sys.stdout`.

After parsing, the script calls the libc++ symbol extraction helper on the library path. It filters the result to standard-library symbols, pretty-prints each symbol with a very wide width to keep each symbol on one line, sorts those strings, joins them with newline separators, and writes the final text to the output handle.

## Dependencies

The script uses Python standard library modules `argparse`, `io`, `pprint`, and `sys`.

It depends on local libc++ Python modules:

- `libcxx.sym_check.extract`
- `libcxx.sym_check.util`

Those modules likely depend on platform symbol tools and object format support, but this file abstracts that behind `extract_symbols`.

## Integration Points

This script integrates with libc++ ABI maintenance. Its output can be checked into ABI list files, compared against existing baselines, or used by symbol checking utilities.

The output format is defined indirectly by `pprint.pformat` of the symbol data structure. That makes the symbol extractor's schema part of the integration contract. The `newline="\n"` behavior makes output stable across platforms when writing files.

## Risks

The output is stable only if the underlying symbol dictionaries and their `pprint` representation stay stable. Schema changes in `libcxx.sym_check.extract` can affect generated ABI lists even if exported symbols have not changed.

The script does not close an explicitly opened output file itself. Process exit will close it, but embedding `main()` in a longer-running process would leave that responsibility unclear.

The script performs no direct validation that the input path is a shared library. Invalid inputs fail inside the extraction helper.

## Test/Build Signals

Useful checks include:

- `python3 -m py_compile sources/llvm-project/libcxx/utils/generate_abi_list.py`.
- Running the script on a known libc++ shared library and verifying deterministic sorted output.
- Running with `-o` and checking that line endings are LF.
- Unit-level tests can mock `libcxx.sym_check.extract.extract_symbols` and `filter_stdlib_symbols` to verify formatting, sorting, and output behavior.
