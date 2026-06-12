# Research: sources/gcc/libgo/go/embed/internal/embedtest/testdata/.hidden/more/tip.txt

## Purpose
This fixture checks whether a non-hidden descendant inside a hidden ancestor remains hidden for embed purposes. It separates the effect of ancestor visibility from the visibility of the leaf directory.

## Important APIs/Data Structures
The key structure is the path `.hidden/more/tip.txt`, where only the top-level directory is hidden. The short text content is incidental and serves only as a recognizable payload if included.

## Control Flow
The file itself does nothing. Tests perform the control flow by traversing embedded directories and verifying whether ancestry-based hiding suppresses this otherwise ordinary nested file.

## Dependencies
It depends on Go embed path matching semantics and on the fixture directory hierarchy remaining intact. There are no code or library dependencies in the file.

## Integration Points
It sits beside `.hidden/.more/tip.txt` and `.hidden/_more/tip.txt` so tests can compare ancestor-hidden plus child-visible, ancestor-hidden plus child-dot-hidden, and ancestor-hidden plus child-underscore-hidden scenarios.

## Risks
Because only the ancestor is hidden, misunderstandings in recursive filtering logic can easily surface here first. Renaming `more` or moving the file would blur the distinction this fixture is meant to capture.

## Test/Build Signals
The one-hidden-ancestor path structure is the signal. Its placement in the embed test data matrix indicates the file is there to prove recursive visibility rules, not to exercise content parsing.
