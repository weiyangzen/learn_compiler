# Research: sources/gcc/libgo/go/cmd/go/internal/imports/testdata/illumos/tags.txt

## Purpose
This file supplies build-tag input for an `internal/imports` test case. The test harness reads these whitespace-separated tags and asks the import-selection logic which files or packages should be considered active for this platform profile.

## Important APIs/Data Structures
The data structure is a flat tag token list: `illumos amd64`. In the listed cases this is either a concrete `GOOS/GOARCH` pair or the wildcard `*`, which deliberately broadens matching behavior.

## Control Flow
There is no internal branching. The consumer tokenizes the file, builds an active tag set, and then compares the import-selection result against the sibling `want.txt` file in the same directory.

## Dependencies
The file depends on the `cmd/go/internal/imports` testdata convention and on the sibling file in the same scenario directory. It also depends on stable whitespace parsing: spaces split tags in `tags.txt`, while newlines delimit expected results in `want.txt`.

## Integration Points
Its integration point is entirely by path and filename. The parent directory names the scenario, and the paired `tags.txt`/`want.txt` files together define one table-driven test case for import filtering under specific build-tag conditions.

## Risks
These files are deliberately tiny, so small textual edits have outsized impact. Reordering lines, adding blank lines, changing wildcard usage, or altering a platform token can flip the expected import set and make the test fail in ways that look like algorithm regressions.

## Test/Build Signals
This file contains 1 token(s). Tokens such as `illumos amd64` are the key signals because platform and wildcard handling are exactly what the surrounding test is trying to validate.
