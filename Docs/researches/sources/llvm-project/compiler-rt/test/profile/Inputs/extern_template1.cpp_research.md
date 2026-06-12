# Research: sources/llvm-project/compiler-rt/test/profile/Inputs/extern_template1.cpp

## Purpose
This file is a Instrumentation profile support input. It supplies helper code, headers, DSOs, or small scenarios included by profile runtime tests. Source comments note: define USE include "extern_template.h"

## Important APIs/data structures
includes `"extern_template.h"`; defines or references key symbols `foo`.
High-signal call sites or macros include `foo`, `doIt`.

## Control flow
This support file has no standalone harness in the listed path; another profile or ORC test compiles, links, or loads it to exercise a particular runtime edge.

## Dependencies
Depends on `"extern_template.h"`.

## Integration points
Integrates as a support source compiled or included by higher-level profile tests, often to build DSOs, split translation units, or shared headers.

## Risks
the main risk is silent drift between this minimal fixture and the runtime behavior it is meant to pin down.

## Test/build signals
No inline lit directives are present; this file is consumed as support input or suite configuration rather than as a standalone test command stream. No FileCheck patterns are embedded in this file.
