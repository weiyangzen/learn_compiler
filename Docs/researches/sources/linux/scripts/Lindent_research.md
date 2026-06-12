# Research: sources/linux/scripts/Lindent

## Purpose
`Lindent` is a shell wrapper around GNU `indent` that applies Linux kernel formatting parameters.

## Important APIs/data structures
It builds a `PARAM` string with kernel style options and conditionally adds `-il0` for indent version 2.2.10 or newer.

## Control flow
The script queries `indent --version`, parses major/minor/patch fields with `cut`, adjusts parameters based on version comparisons, and executes `indent $PARAM "$@"`.

## Dependencies
It depends on `/bin/sh`, GNU `indent`, `cut`, and version output in the expected space/dot-separated format.

## Integration points
Developers can run it manually on source files; it is not part of the normal kernel compilation path.

## Risks
The version parser is simple and may fail on unusual version strings. Running it rewrites source formatting, so use on modern code should be deliberate.

## Test/build signals
A zero exit from `indent --version` and formatted output/files are the main signals; failure to parse a version exits with status 1.
