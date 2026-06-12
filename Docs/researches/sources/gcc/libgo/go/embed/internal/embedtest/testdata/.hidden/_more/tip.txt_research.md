# Research: sources/gcc/libgo/go/embed/internal/embedtest/testdata/.hidden/_more/tip.txt

## Purpose
This fixture tests a mixed hidden-path case: a dot-hidden ancestor containing an underscore-prefixed child directory. It helps embed tests confirm that hidden ancestry remains significant even when descendant naming uses a different hiding convention.

## Important APIs/Data Structures
The significant structure is the path `.hidden/_more/tip.txt`, not the short text payload. The file is an inert content leaf used to tell whether traversal rules include or exclude mixed hidden segments.

## Control Flow
There is no runtime behavior inside the file. Tests drive the control flow by evaluating glob patterns or default visibility rules and then checking whether this path appears in embedded results.

## Dependencies
It depends on filesystem support for dot and underscore prefixes and on the embed test harness implementing the expected visibility semantics. The file has no direct code dependencies.

## Integration Points
It integrates with sibling fixtures under `.hidden/.more`, `.hidden/more`, and `_hidden` to form a matrix of path cases. That matrix lets tests isolate whether exclusion is caused by the current segment, an ancestor, or both.

## Risks
Mixed-path fixtures are easy to misunderstand, which can lead to over-broad or under-broad embed rules. As with similar fixtures, moving or renaming directories is more dangerous than editing the text payload.

## Test/Build Signals
The mixed dot-plus-underscore directory chain is the main signal of purpose. Being grouped with other visibility fixtures indicates the test intent is path semantics, not text content.
