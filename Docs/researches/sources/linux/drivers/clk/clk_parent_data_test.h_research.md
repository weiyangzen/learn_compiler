# Research: sources/linux/drivers/clk/clk_parent_data_test.h

## Purpose
`clk_parent_data_test.h` is a tiny shared constant header for the clock KUnit parent-data tests. It centralizes the canonical parent names and firmware names used to validate `struct clk_parent_data` resolution precedence in `clk_test.c`.

## Important APIs/data structures
- `CLK_PARENT_DATA_1MHZ_NAME`: legacy-style parent clock name string.
- `CLK_PARENT_DATA_PARENT1`: firmware name used in OF-based parent lookup tests.
- `CLK_PARENT_DATA_PARENT2`: firmware/consumer identifier string used in device-backed lookup tests.
- `CLK_PARENT_DATA_50MHZ_NAME`: named parent string for the 50 MHz test clock.
- No functions or structs are defined here; it is purely symbolic test data.

## Control flow
- No runtime control flow exists in this header.
- The constants are consumed by parameterized KUnit cases in `clk_test.c` to build `struct clk_parent_data` variants covering lookup by `index`, `fw_name`, `name`, and precedence combinations.

## Dependencies
- Header guard only; no external includes.
- Semantic dependency on DT overlays and test fixtures declared elsewhere that must expose matching provider names and consumer IDs.

## Integration points
- Included by `sources/linux/drivers/clk/clk_test.c`.
- Supports both OF-node and `struct device` parent-data test variants by keeping the string values consistent across those suites and the backing overlays.

## Risks
- Because these are raw string constants, any drift between this header and the overlay/provider fixtures will silently invalidate the intent of parent-resolution tests.
- The file has no local compile-time checks tying constants to actual test data; failures appear only when the KUnit cases execute.

## Test/build signals
- Its correctness is exercised indirectly by the `clk_register_clk_parent_data_of_suite` and `clk_register_clk_parent_data_device_suite` cases in `clk_test.c`.
- Build impact is minimal, but semantic changes here can flip multiple parameterized tests from validating precedence rules to producing false negatives.
