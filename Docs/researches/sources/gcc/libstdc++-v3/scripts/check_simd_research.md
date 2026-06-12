# Research: sources/gcc/libstdc++-v3/scripts/check_simd

## Purpose
Generates build directories and makefiles for experimental SIMD tests, selecting target-specific compiler flags and simulators from either a configuration file or built-in defaults.

## Important APIs/Data Structures
- Inputs: `srcdir`, `builddir`, and extra `CXXFLAGS`.
- External helper: `$builddir/scripts/testsuite_flags`.
- Shell function `define_target(name, flags, sim)` used to store per-target flag/simulator records.
- Key variables: `target_triplet`, `target_list`, `list`, `flags`, `sim`, and derived `subdir`.

## Control Flow
The script discovers the compiler and include flags, then chooses a target configuration source: `$CHECK_SIMD_CONFIG`, the inherited `target_list`, or a triplet-based default. It defines a baseline `unix` target, expands brace expressions in `target_list`, and for each resulting target fragment combines stored target flags with suffix flags from the list entry. It then removes any stale makefile for that subdir and invokes `testsuite/experimental/simd/generate_makefile.sh` to generate a target-specific test makefile.

## Dependencies
Depends on a POSIX shell, `testsuite_flags`, the compiler's `-dumpmachine` output, `sed`, and `testsuite/experimental/simd/generate_makefile.sh`.

## Integration Points
This script bridges configured compiler settings into the experimental SIMD testsuite. It emits generated makefiles under `$builddir/testsuite/simd/...`, one per target/flag combination.

## Risks
Configuration comes from shell-sourced data and `eval`, so malformed target definitions can break parsing or inject unintended shell behavior. The target-list brace expansion is implemented with text rewriting and may be hard to reason about for complex expressions.

## Test/Build Signals
The visible outputs are generated `simd/<sanitized-flag-set>/Makefile` trees and printed subdirectory names. Triplet-based default target selection is the clearest build-time signal that host architecture influences test generation.
