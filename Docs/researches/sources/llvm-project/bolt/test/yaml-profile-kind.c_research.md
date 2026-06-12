# Research: sources/llvm-project/bolt/test/yaml-profile-kind.c

## Purpose
This test verifies that YAML profile output records whether block order is DFS-based.

## Important APIs/data structures
The program is a trivial `main`. Embedded `FDATA` provides a single basic profile record. The YAML output is the data structure under inspection.

## Control flow
The executable itself returns zero; the lit commands run BOLT twice and inspect generated YAML.

## Dependencies
It uses `%clang`, `link_fdata`, `llvm-bolt`, and `FileCheck`.

## Integration points
The test targets profile emission with `-w` and option `--profile-use-dfs`.

## Risks
Changing YAML schema names or defaults will affect this test. The source program is intentionally minimal to isolate profile metadata.

## Test/build signals
Without `--profile-use-dfs`, YAML must contain `dfs-order: false`; with the option, it must contain `dfs-order: true`.
