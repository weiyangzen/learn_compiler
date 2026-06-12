# Research: sources/gcc/libgomp/testsuite/libgomp.c/declare-variant-4.h

## Purpose
Defines the AMDGCN ISA/generic variant table used to verify `declare variant` matching on many gfx architectures.

## Important APIs/Data Structures
Principal OpenMP constructs are declare target; declare variant(gfx900) match(device = {isa("gfx900")}); declare variant(gfx902) match(device = {isa("gfx902")}); declare variant(gfx904) match(device = {isa("gfx904")}); declare variant(gfx906) match(device = {isa("gfx906")}); declare variant(gfx908) match(device = {isa("gfx908")}); ... .

## Control Flow
Control flow is mostly declarative: the header defines a base target function, a set of ISA-specific alternates, and `declare variant` mappings that wrapper tests later exercise.

## Dependencies
There are no notable source includes or special `dg-*` requirements here; the test mainly depends on baseline libgomp/OpenMP runtime support and the compiler honoring the directives present in the file.

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
