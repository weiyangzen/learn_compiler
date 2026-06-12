# Research: sources/linux/tools/memory-model/scripts/checkalllitmus.sh

## Purpose
Runs LKMM verification over all top-level `.litmus` tests in `litmus-tests` and reports whether each result matches the expected `Result:` annotation.

## Important APIs/Data Structures
The script sources `scripts/parseargs.sh`, uses `litmusdir=litmus-tests`, respects `LKMM_DESTDIR` and `LKMM_HW_MAP_FILE`, and delegates individual checks to `scripts/checklitmus.sh`. Hardware mapping mode filters through `scripts/simpletest.sh`.

## Control Flow
It validates that `litmus-tests` is accessible, mirrors new subdirectories into `LKMM_DESTDIR` when needed, loops over `litmus-tests/*.litmus`, optionally skips complex tests in hardware mode, runs each check, records any failure, and exits nonzero with a mismatch banner if needed.

## Dependencies
Requires Bash, sourced argument parsing, sibling scripts `checklitmus.sh` and `simpletest.sh`, a readable/executable `litmus-tests` directory, and the broader LKMM/herd tooling invoked by delegated scripts.

## Integration Points
Used as a batch validation gate for Linux memory-model litmus tests. It is intentionally serial and writes per-test `.out` files through the delegated checker.

## Risks
The glob only covers top-level `litmus-tests/*.litmus`, while directory mirroring considers nested directories. It does not quote `$litmusdir` and `$i` everywhere, though the fixed directory name avoids most issues. Serial execution can be slow for large test sets.

## Test/Build Signals
Signals are exit code 0 and “All litmus tests verified as was expected.” on success, or exit code 1 plus “^^^ VERIFICATION MISMATCHES” when any test disagrees.
