# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/function-not-offloaded.c

## Purpose
This negative link test ensures the offloading pipeline rejects a host-only function that is referenced from offloaded code without being marked for inclusion.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc declare create (var)`, `#pragma acc parallel`.

## Control Flow
The file declares one created variable, defines `foo()` without any routine/offload inclusion attribute, and calls it from inside a `parallel` region.

## Dependencies
This file has no normal `#include` dependencies beyond implicit compiler builtins. Dejagnu metadata in the header uses `dg-do`, `dg-excess-errors`, `dg-error`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. The integration boundary is the offload linker: it must reject a device-side call to a function that was not marked for offloading.

## Risks
The risk is silent host fallback or incorrect offload linking that lets an unavailable routine slip into device code generation, which would later fail less clearly.

## Test/Build Signals
The expected signal is a compile/link failure with the specific error that `foo` was referenced in offloaded code but not marked for inclusion. This is primarily a link/build regression. The meaningful signal is successful offload compilation and linking, not a runtime numerical result.
