# Research: sources/llvm-project/libcxx/test/std/experimental/lit.local.cfg

## Purpose
This configuration file adjusts lit behavior for the lit configuration for a test subtree subtree, using local Python config state rather than C++ runtime assertions.

## Important APIs/data structures
The important surface is the named standard-library facility inferred from the test path and comments; the file intentionally keeps supporting data structures minimal.

## Control flow
Lit executes this file while configuring the subtree; the active statements are: if "c++experimental" not in config.available_features:; config.unsupported = True.

## Dependencies
No explicit includes or lit directives appear; the file depends mainly on the surrounding libc++ test harness discovering it by path.

## Integration points
Integrated as a libc++ `lit configuration for a test subtree` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. The configuration file affects child tests in its subtree rather than testing a library API directly. Because the API is experimental, availability and namespace wiring are part of the integration contract.

## Risks
Experimental-library APIs may be gated by feature availability and can move or change namespace details. Configuration drift can silently skip or misconfigure an entire subtree of tests.

## Test/build signals
Configuration signal: lit must parse this file and apply the listed feature or substitution changes without error.
