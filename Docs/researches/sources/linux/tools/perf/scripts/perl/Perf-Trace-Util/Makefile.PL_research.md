# Research: sources/linux/tools/perf/scripts/perl/Perf-Trace-Util/Makefile.PL

## Purpose
`Makefile.PL` generates a Makefile for the Perl `Perf::Trace::Context` XS extension.

## Important APIs and Data Structures
It calls `ExtUtils::MakeMaker::WriteMakefile()` with module name, version source, author metadata, include/define settings, and `Context.o` as the object.

## Control Flow
When invoked by Perl, the file loads MakeMaker and emits build rules based on the provided metadata.

## Dependencies
It depends on Perl 5.10, `ExtUtils::MakeMaker`, the local `Context.c`, and headers reachable through the configured include paths.

## Integration Points
The generated Makefile builds the Perl context extension loaded by `Perf::Trace::Context.pm`.

## Risks
Include paths are minimal and may depend on being invoked from the expected perf build directory. Version metadata comes from the `.pm` file, so that file must remain parseable.

## Test and Build Signals
Running `perl Makefile.PL` followed by `make` should build `Context.o` and the extension module without missing header or symbol errors.
