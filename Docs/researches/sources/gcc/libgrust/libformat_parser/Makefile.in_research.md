# Research: sources/gcc/libgrust/libformat_parser/Makefile.in

## Purpose
Generated Automake makefile template for the Rust format-parser directory, carrying the expanded configuration variables and the custom Cargo rule into configured builds.

## Important APIs/Data Structures
Contains the standard Automake variable matrix plus the custom `LIBFORMAT_PARSER` and Rust build rule inherited from `Makefile.am`.

## Control Flow
After `configure` substitutes host, target, toolchain, and path variables, `make` follows this file to drive the local Rust archive build.

## Dependencies
Depends on `configure.ac`, Automake 1.15.1, GCC config macros, and a configured build tree.

## Integration Points
Integrates the Rust parser build into the same build-system conventions as the rest of GCC, including out-of-tree builds and verbose/non-verbose modes.

## Risks
Because it is generated, manual edits are ephemeral; any mismatch between `Makefile.am` and the generated file can confuse debugging of Rust build failures.

## Test/Build Signals
Build signals are the standard Automake dependency chain and the presence of the Rust archive target; there are no direct tests.
