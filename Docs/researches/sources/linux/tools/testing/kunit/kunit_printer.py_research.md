# Research: sources/linux/tools/testing/kunit/kunit_printer.py

## Purpose
Provides timestamped and optionally colored output utilities for the KUnit Python tools.

## Important APIs/data structures
Defines `Printer` with `print()`, `print_with_timestamp()`, `red()`, `yellow()`, `green()`, and `color_len()`. Exports `stdout = Printer()` and `null_printer = Printer(print=False)`.

## Control flow
The constructor decides whether to emit ANSI color based on whether the output is a TTY and whether printing is enabled. Print calls route to the wrapped file object; color helpers wrap text only when color is enabled.

## Dependencies
Uses `datetime`, `sys.stdout`, and typing. Used by `kunit.py` and `kunit_parser.py`.

## Integration points
`stdout` is the default visible printer for CLI output. `null_printer` lets `kunit.py --summary` and `--failed` suppress verbose parser progress while still computing results.

## Risks
The constructor parameter named `print` shadows the built-in within method scope, though methods call the built-in by name in a different scope. `color_len()` assumes red color wrapping length is representative for all colors.

## Test/build signals
Indirectly exercised by parser and CLI unit tests that mock `Printer.print()` and assert output fragments.
