# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/tests/utils.c

## Purpose
This KUnit file tests the iwlwifi utility function that averages negative dBm values encoded as unsigned magnitudes.

## Important APIs/data structures
The file imports namespace `IWLWIFI`, includes `../iwl-utils.h`, and defines parameter cases in `struct average_neg_db_case`. The function under test is `iwl_average_neg_dbm()`.

## Control flow
Each test case supplies an array of encoded negative dBm values and an expected signed result. `test_average_neg_db()` calls `iwl_average_neg_dbm()` on the original order, then reverses the array and calls it again, verifying both result value and order independence. Cases cover full arrays, partially filled arrays using `0xff` sentinels, extremes, and rounding thresholds around -79/-80 dBm.

## Dependencies
The test depends on KUnit, the iwlwifi utility header, and the exported `IWLWIFI` namespace. It uses `ARRAY_SIZE()` and KUnit parameter helpers.

## Integration points
This suite is built into the iwlwifi KUnit module and protects utility behavior likely used by signal/noise averaging code in driver paths.

## Risks
The sentinel value `0xff` is part of the assumed input convention. If the production helper changes the meaning of empty samples or rounding, the test cases must be reviewed. The suite does not test every possible array length or mixed edge value, but it targets key boundary behavior.

## Test/build signals
The KUnit suite name is `iwl-average-db`. Passing signals mean negative dBm averaging handles extreme values, partial arrays, rounding, and input order as expected.
