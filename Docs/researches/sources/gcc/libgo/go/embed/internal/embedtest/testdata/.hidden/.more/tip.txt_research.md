# Research: sources/gcc/libgo/go/embed/internal/embedtest/testdata/.hidden/.more/tip.txt

## Purpose
This fixture tests embed behavior for nested hidden directories where both ancestor and descendant names begin with dots. It helps confirm that recursively hidden paths remain hidden under embed selection rules.

## Important APIs/Data Structures
The content is a single macro joke line, but the important structure is the path `.hidden/.more/tip.txt`. Tests care that both path segments are dot-prefixed and therefore subject to hidden-file handling.

## Control Flow
The file itself has no control flow. Embed tests attempt to match directory trees and then verify whether this file is omitted by default or included only when patterns explicitly permit hidden content.

## Dependencies
It depends on the embed test package's pattern logic and on the filesystem preserving the dot-prefixed directory names. There are no code-level dependencies.

## Integration Points
This file is one of several near-duplicate fixtures placed in hidden and underscore-prefixed directories to compare rule behavior precisely. It is useful for asserting that hidden ancestry matters even when the leaf filename is ordinary.

## Risks
Path-sensitive fixtures are easy to mis-handle in tools that skip dotfiles by default, which can cause accidental omission from archives or fixture-generation scripts. Changing directory names would undermine the test more than changing the text content.

## Test/Build Signals
The double-hidden path is the signal: it exists to encode a directory-visibility scenario. Its placement under `embed/internal/embedtest/testdata` confirms it is consumed only by embed-focused tests.
