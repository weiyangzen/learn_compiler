# Research: sources/linux/scripts/Makefile.context-analysis

## Purpose
This fragment defines Clang thread-safety/context-analysis flags for kernel builds with `CONFIG_WARN_CONTEXT_ANALYSIS`.

## Important APIs/data structures
It exports `CFLAGS_CONTEXT_ANALYSIS`, containing `-DWARN_CONTEXT_ANALYSIS`, late attribute parsing, thread-safety warning families, and optional suppression mappings.

## Control flow
The file creates one flag list and conditionally adds `--warning-suppression-mappings` when global context analysis is not enabled.

## Dependencies
It depends on Clang support for experimental thread-safety attributes and the suppression file under `scripts/`.

## Integration points
`Makefile.lib` applies these flags to objects opted into context analysis through `CONTEXT_ANALYSIS` variables and config settings.

## Risks
Compiler support is specialized; enabling the flags broadly can create noisy or unsupported diagnostics.

## Test/build signals
Compile commands for opted-in files should include `-Wthread-safety*` flags and either use or omit the suppression mapping according to configuration.
