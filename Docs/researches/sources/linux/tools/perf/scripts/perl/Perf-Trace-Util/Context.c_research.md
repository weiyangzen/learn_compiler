# Research: sources/linux/tools/perf/scripts/perl/Perf-Trace-Util/Context.c

## Purpose
`Context.c` is generated Perl XS glue exposing selected perf scripting context helpers to Perl trace scripts.

## Important APIs and Data Structures
It defines XS wrappers for `Perf::Trace::Context::common_pc`, `common_flags`, and `common_lock_depth`. Each wrapper converts a Perl scalar integer into `struct scripting_context *` and returns an integer field.

## Control Flow
Perl calls the exported functions, XS validates the argument count, casts the context pointer, calls the corresponding perf C helper, pushes the integer result, and returns one Perl value. The boot function registers the XS symbols.

## Dependencies
It includes Perl XS headers and `../../../util/trace-event.h`. It is generated from `Context.xs` by ExtUtils::ParseXS.

## Integration Points
`Perf::Trace::Context.pm` loads this extension, and Perl perf scripts use it to access common trace fields not passed directly as handler arguments.

## Risks
The file warns that edits are lost because it is generated. Pointer passing relies on perf script providing a valid context scalar. ABI drift in `struct scripting_context` helpers or Perl XS APIs can break builds.

## Test and Build Signals
Signals include successful `Makefile.PL`/XS build and `check-perf-trace.pl` printing common preempt count, flags, and lock depth.
