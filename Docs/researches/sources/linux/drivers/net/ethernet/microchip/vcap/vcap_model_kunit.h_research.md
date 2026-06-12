# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_model_kunit.h

## Purpose
This header exposes the Microchip VCAP KUnit test model to test code. It is a narrow declaration file for the static model defined in `vcap_model_kunit.c`.

## Important APIs/data structures
The header declares `extern const struct vcap_info kunit_test_vcaps[]` and `extern const struct vcap_statistics kunit_test_vcap_stats`. The first symbol is the indexed VCAP descriptor table; the second is the aggregate statistics/name descriptor for the same model.

## Control flow
The header has no control flow. It uses include guards and publishes two extern declarations.

## Dependencies
The declarations require the including translation unit to know `struct vcap_info` and `struct vcap_statistics`, normally through the VCAP API headers. The header itself does not include those definitions, so include ordering matters for consumers.

## Integration points
KUnit test sources include this header when they need the test VCAP fixture. It forms the contract between generated-style model data and test code that validates VCAP API behavior.

## Risks
The main risk is an include-order dependency: consumers must include the VCAP API type definitions before or alongside this header. Another risk is symbol mismatch if the C file changes the exported fixture names without updating the declarations.

## Test/build signals
Compilation of KUnit users is the primary signal. Link success confirms that `vcap_model_kunit.c` provides the declared symbols, and test execution confirms that the fixture metadata is usable by VCAP KUnit paths.
