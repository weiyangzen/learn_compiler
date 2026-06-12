# Research: sources/gcc/libgo/go/embed/internal/embedtest/testdata/.hidden/fortune.txt

## Purpose
This fixture covers the simplest hidden-directory case for embed tests: a file directly under a dot-prefixed directory. It establishes the baseline expectation for exclusion or explicit inclusion of hidden content.

## Important APIs/Data Structures
The relevant structure is the path `.hidden/fortune.txt`. The payload is a short terminal-warning style string, used only so tests can verify exact contents if the file is successfully embedded.

## Control Flow
There is no internal logic. The surrounding tests determine whether default embedding skips this file and whether explicit patterns can surface it.

## Dependencies
It depends on the embed test harness and on the repository preserving the hidden directory name. There are no compile-time or library dependencies inside the file itself.

## Integration Points
This file is the anchor point for comparisons against `_hidden/fortune.txt` and `-not-hidden/fortune.txt`. Together they define the repo's intended semantics for dot-hidden, underscore-hidden, and ordinary unusual paths.

## Risks
Changing the directory name or moving the file would invalidate visibility assertions immediately. Editors or archive tools that ignore hidden files can also accidentally drop it from derived artifacts.

## Test/Build Signals
The dot-prefixed parent directory is the obvious test signal. Its mirrored siblings under other naming schemes show that it participates in a broader visibility test matrix rather than content-oriented testing.
