# Research: sources/llvm-project/libcxx/test/std/depr/depr.str.strstreams/lit.local.cfg

## Purpose
This configuration file adjusts lit behavior for the deprecated strstream conformance subtree, using local Python config state rather than C++ runtime assertions.

## Important APIs/data structures
Primary APIs/data structures: `std::strstream`, `std::strstreambuf`.

## Control flow
Lit executes this file while configuring the subtree; the active statements are: if "no-localization" in config.available_features:; config.unsupported = True.

## Dependencies
No explicit includes or lit directives appear; the file depends mainly on the surrounding libc++ test harness discovering it by path.

## Integration points
Integrated as a libc++ `deprecated strstream conformance` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. The configuration file affects child tests in its subtree rather than testing a library API directly.

## Risks
Deprecated `strstream` behavior is fragile because ownership, null termination, and `freeze` state affect buffer lifetime and leak risk. Configuration drift can silently skip or misconfigure an entire subtree of tests.

## Test/build signals
Configuration signal: lit must parse this file and apply the listed feature or substitution changes without error.
