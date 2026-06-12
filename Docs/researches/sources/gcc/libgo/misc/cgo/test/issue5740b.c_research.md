# Research: sources/gcc/libgo/misc/cgo/test/issue5740b.c

## Purpose
This tiny file is part of a two-translation-unit regression checking that distinct C globals and accessors remain separate across cgo compilation.

## Important APIs/Data Structures
It defines a file-local `static volatile int val = 3` and exports `test5740b()` to read it.

## Control Flow
The exported function simply returns the current volatile value. Volatile forces an actual load and prevents the compiler from optimizing the symbol away as an unused constant.

## Dependencies
It depends only on ordinary C compilation and its companion issue 5740 file for the full test scenario.

## Integration Points
The pair of files is used by the issue 5740 regression to ensure cgo/linkage keeps multiple small C objects distinct.

## Risks
Because the file is intentionally minimal, the main risk is accidental deduplication or over-optimization in unusual build flows rather than algorithmic bugs.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
