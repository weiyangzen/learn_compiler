# Research: sources/linux/scripts/spdxcheck-test.sh

## Purpose
`spdxcheck-test.sh` is a smoke test wrapper for the SPDX license checker.

## Important APIs/Data Structures
It has no functions or data structures. The script iterates over `Makefile` and `Documentation/images/logo.gif`, then runs a full tree check.

## Control Flow
For each sample file, it invokes `python3 scripts/spdxcheck.py $FILE` and then pipes the same file through stdin mode. Finally it runs `python3 scripts/spdxcheck.py > /dev/null` for the complete tree.

## Dependencies
It depends on POSIX shell, Python 3, `scripts/spdxcheck.py`, a kernel tree with the sample paths, and the checker's Python dependencies.

## Integration Points
This is a lightweight validation script for SPDX checker behavior on text, binary, stdin, and full-tree inputs.

## Risks
It has no `set -e`, so shell behavior depends on how it is invoked; a failing command may not stop subsequent checks in all contexts. The sample binary path must exist in the tree being tested.

## Test/Build Signals
Passing means all invoked `spdxcheck.py` runs exit zero. Any parser traceback or SPDX error from the checker is a failure signal.
