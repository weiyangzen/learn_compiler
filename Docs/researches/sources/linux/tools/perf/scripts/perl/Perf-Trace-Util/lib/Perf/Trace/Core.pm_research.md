# Research: sources/linux/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Core.pm

## Purpose
`Core.pm` provides Perl helpers for perf script field decoding, especially trace flags, flag fields, and symbolic fields.

## Important APIs and Data Structures
It exports `define_flag_field`, `define_flag_value`, `flag_str`, `dump_flag_fields`, `define_symbolic_field`, `define_symbolic_value`, `symbol_str`, `dump_symbolic_fields`, and `trace_flag_str`. Internal hashes store trace flag names, flag-field values, and symbolic values.

## Control Flow
Perf script-generated code can define field metadata as events are discovered. Handlers call `flag_str()` or `symbol_str()` to format numeric fields. Dump helpers print registered metadata for debugging.

## Dependencies
It uses core Perl modules and `Exporter`; there are no XS dependencies in this module.

## Integration Points
Perl trace scripts use it to make event output human-readable. `check-perf-trace.pl` exercises both symbolic and flag formatting paths.

## Risks
Undefined fields return empty or undefined values, so output can silently degrade if metadata is missing. Trace flag handling only names known bits.

## Test and Build Signals
Scripts that decode softirq vectors or `gfp_flags` should produce symbolic names. Importing the module should not require compiled components.
