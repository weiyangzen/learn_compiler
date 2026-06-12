# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/allocator_config_test.cpp

## Purpose
`allocator_config_test.cpp` verifies that Scudo allocator configuration wrapper templates supply correct default values and correctly pick up optional user-provided flags and types.

## Important APIs and Data Structures
The file defines minimal test configs: `TestBaseConfig`, optional top-level memory-tagging config, base primary config, primary configs with optional random offset or condition variable type, secondary no-cache config, and secondary cache config with custom entry array size. The single test case exercises `BaseConfig`, `PrimaryConfig`, and `SecondaryConfig` wrappers.

## Control Flow
The test constructs only types and calls static getters. It first validates top-level defaults, then primary defaults and optional overrides, then secondary cache defaults and optional cache entry count override. `std::is_same_v` confirms that optional `ConditionVariableT` is propagated.

## Dependencies
The file includes the Scudo unit-test harness, allocator configuration headers, common helpers, secondary allocator definitions, string utilities, and `<type_traits>`.

## Integration Points
The test validates the configuration layer used by primary and secondary allocator templates. It indirectly guards assumptions in `primary64.h` and `secondary.h` that call configuration getters regardless of whether a config explicitly defines every optional field.

## Risks
Because this is a compile-time/static getter test, it does not validate allocator runtime behavior. It can miss optional fields not covered by the test's synthetic configs.

## Test and Build Signals
The test is part of `SCUDO_UNIT_TEST_SOURCES` in the Scudo test CMake and runs under the `ScudoAllocatorConfigTest` suite. Passing signals that default config wrappers remain source-compatible with minimal configs.
