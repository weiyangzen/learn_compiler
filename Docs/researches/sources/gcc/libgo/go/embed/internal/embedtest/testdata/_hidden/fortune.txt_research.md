# Research: sources/gcc/libgo/go/embed/internal/embedtest/testdata/_hidden/fortune.txt

## Purpose
This fixture tests underscore-prefixed hidden-path behavior in embed tests. It complements `.hidden/fortune.txt` to ensure underscore-based exclusion rules are handled distinctly but consistently.

## Important APIs/Data Structures
The path `_hidden/fortune.txt` is the critical datum. The content is the same terminal-warning style message used in related fixtures, allowing tests to reuse exact-value checks while varying only path semantics.

## Control Flow
There is no executable logic. Test code embeds directory trees and decides whether this file should be visible based on underscore-prefix rules or explicit include patterns.

## Dependencies
It depends on the embed harness interpreting underscore-prefixed path segments as special when required by the tests. There are no direct compile-time dependencies.

## Integration Points
The file integrates with the hidden-path matrix alongside `.hidden` and `-not-hidden` fixtures. Its role is to prove that underscore handling is intentional and not a side effect of dotfile logic.

## Risks
Different tooling may not agree on underscore-hidden conventions, so test expectations must come from the package contract, not external filesystem norms. Renaming the directory removes the scenario entirely.

## Test/Build Signals
The underscore-prefixed directory is the primary test signal. Its mirrored content and naming relative to `.hidden/fortune.txt` make it obvious that path classification, not payload variation, is being tested.
