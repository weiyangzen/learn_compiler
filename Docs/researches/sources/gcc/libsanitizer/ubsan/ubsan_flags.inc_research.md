# Research: sources/gcc/libsanitizer/ubsan/ubsan_flags.inc

## Purpose
Provides the canonical X-macro list of UBSan runtime options, their default values, and their help text.

## Important APIs/Data Structures
- Build/feature gates: `UBSAN_FLAG`.

## Control Flow
There is no direct control flow here. The table is reused to generate struct fields, default initializers, and parser registrations without duplicating option definitions.

## Dependencies
Important compile/runtime gates: `UBSAN_FLAG`.

## Integration Points
It is included by `ubsan_flags.h` and `ubsan_flags.cpp`, and its descriptions surface in `--help` output for sanitizer options.

## Risks
This file is deceptively central: editing one row changes defaults, parser registration, and documentation simultaneously. Poor wording or bad defaults here can make the runtime much harder to operate.

## Test/Build Signals
Build health is reflected in parser and flag-struct generation succeeding everywhere this file is included. Runtime signals are visible via option help and default runtime behavior.
