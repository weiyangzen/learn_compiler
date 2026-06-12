# Research: sources/llvm-project/lldb/examples/customization/bin-utils/binutils.py

## Purpose
Provides LLDB Python customization commands for displaying integer bit representations.

## Important APIs/Data Structures
- `binary(n, width=None)` returns a list of bits for an unsigned integer, optionally padded.
- `twos_complement(n, width)` returns a width-limited two's-complement bit list or `None` if out of range.
- `positions(width)` formats bit-position labels.
- `utob` and `itob` are LLDB command callbacks for unsigned and signed conversions.

## Control Flow
Command callbacks split the command line, parse integer arguments with base auto-detection, determine verbose mode, compute bits, reject insufficient width, optionally print bit positions, and print the bit list.

## Dependencies
Pure Python, no imports in this file. Callback signatures follow LLDB Python command conventions.

## Integration Points
Loaded into LLDB as a Python command script. Users can bind `utob`/`itob` as commands to inspect values while debugging.

## Risks
Argument parsing uses broad `except`, so parsing errors only print usage. Negative or zero widths are normalized inconsistently between unsigned and signed paths. Large widths produce large Python lists and output.

## Test/Build Signals
Runtime signals are successful LLDB command invocation and expected bit-list output for positive, negative, boundary, width-padding, and insufficient-width cases.
