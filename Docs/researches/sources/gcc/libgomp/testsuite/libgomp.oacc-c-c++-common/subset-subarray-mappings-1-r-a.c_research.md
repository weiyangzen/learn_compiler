# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/subset-subarray-mappings-1-r-a.c

## Purpose
Configures the shared subset-subarray mapping regression to use OpenACC runtime-library calls with array-backed storage.

## Important APIs/Data Structures
The file contributes `dg-additional-options` defining `OPENACC_RUNTIME` and `ARRAYS`, then includes `subset-subarray-mappings-1-r-p.c`. All substantive APIs such as `acc_copyin`, `acc_delete`, and profiling callbacks come from the included body.

## Control Flow
After preprocessing, the shared implementation executes using runtime-library mapping calls instead of directives, while host buffers are stack arrays rather than heap pointers.

## Dependencies
Depends on the common implementation, libgomp's OpenACC runtime API, and the testsuite harness. It inherits the shared-memory skip guard from the wrapper.

## Integration Points
This wrapper helps compare whether directive lowering and direct runtime calls keep identical reference-count and subset-mapping behavior when the host object is an actual array.

## Risks
Because array expressions decay differently from pointers at call sites, regressions in size or base-address inference can appear only in this specialization even if the pointer variants pass.

## Test/Build Signals
The effective build signal is the `OPENACC_RUNTIME` plus `ARRAYS` configuration. Success is the shared test body's assertion and callback checks passing under that configuration.
