# Research: sources/gcc/libgrust/rustc-lib/core/benches/num/mod.rs

## Purpose
Module hub for numeric benchmark subtrees and, in this vendored layout, the parent module name used by `benches/lib.rs` to organize numeric benches.

## Important APIs/Data Structures
Provides module structure for `dec2flt` and `flt2dec` subtrees and whatever additional numeric bench code exists in the rest of the file.

## Control Flow
Its effective control flow is compile-time inclusion of numeric benchmark modules so the top-level harness can build them.

## Dependencies
Depends on the child module files and the unstable bench harness.

## Integration Points
Integrates all numeric-formatting and parsing benchmarks under one namespace in `corebenches`.

## Risks
As a structural file, risks are mostly stale module wiring or mismatch with the explicit module declarations at the top level.

## Test/Build Signals
Build signals are module inclusion and successful harness compilation.
