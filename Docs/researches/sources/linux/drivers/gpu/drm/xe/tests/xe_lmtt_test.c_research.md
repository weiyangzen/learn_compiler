# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_lmtt_test.c

## Purpose
This KUnit file validates LMTT operation table selection and behavior for SR-IOV/local memory translation table support.

## Important APIs/Data Structures
It defines a parameter struct containing expected LMTT operation pointers and uses `lmtt_ops_param_get_desc()` plus `KUNIT_ARRAY_PARAM(lmtt_ops, ...)`. The main `test_ops()` case checks expected ops behavior.

## Control Flow
The parameterized test receives an operation parameter, invokes relevant LMTT ops, and asserts the chosen implementation matches expected behavior. `lmtt_suite` registers the parameterized cases.

## Dependencies
It depends on KUnit and the Xe LMTT implementation and operation definitions.

## Integration Points
The suite protects LMTT backend selection used by SR-IOV memory virtualization paths.

## Risks
Operation table mismatches can route LMTT programming to the wrong backend. Since the file is compact, coverage is focused on operation selection rather than full hardware behavior.

## Test/Build Signals
Suite name is `lmtt`. Passing signals are correct operation descriptors and expected behavior for each parameterized backend.
