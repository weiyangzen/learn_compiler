# Research: sources/linux/tools/testing/cxl/test/cxl_translate.c

## Purpose

`cxl_translate.c` is a cxl_test module that validates CXL address translation parameter handling and DPA/HPA translation math for modulo and XOR interleave modes.

## Important APIs/Data Structures

Module parameter `table` accepts test vectors as strings. Constants define maximum table entries, entry length, and expected vector fields. `xormaps`, `hbiw_to_nr_maps`, and `cximsd` model XOR interleave mapping data. Helpers `to_hpa()`, `to_dpa()`, and `to_pos()` compute expected translations. `run_translation_test()`, `parse_test_vector()`, `test_random_params()`, and `test_cxl_validate_translation_params()` drive validation.

## Control Flow

Module init sets up XOR mapping, runs provided table vectors if any, runs random parameter translation tests, and validates parameter rejection/acceptance cases. Each vector computes HPA from DPA/position and verifies reverse DPA and target position calculations. Module exit releases translation test state.

## Dependencies

It depends on CXL core translation APIs, CXIMS data structures, module parameters, random helpers, and CXL namespace imports. It assumes the mocked CXL core built by cxl_test exposes the needed translation functions.

## Integration Points

Built as `cxl_translate.ko` by `test/Kbuild`, it complements the topology module by testing translation math in isolation or with supplied vectors. It imports the CXL namespace to access core helpers.

## Risks

The parser expects exactly seven decimal fields per vector, so malformed vectors are rejected. Random tests are useful for coverage but can complicate reproducing failures unless parameters are logged. XOR map assumptions must stay aligned with CXL core interpretation.

## Test/Build Signals

Module load is the test run. Success/failure is reported through kernel logs and module init return. Supplying the `table=` parameter exercises deterministic vectors; default load runs built-in randomized and parameter-validation checks.
