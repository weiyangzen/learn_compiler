# Research: sources/linux/tools/crypto/tcrypt/tcrypt_speed_compare.py

## Purpose
`tcrypt_speed_compare.py` compares two kernel `tcrypt` speed-test logs and prints per-case and aggregate differences.

## Important APIs/Data Structures
Important functions are `parse_title()`, `parse_item()`, `parse()`, `merge()`, `format()`, and `main()`. Parsed data is a nested dictionary keyed by algorithm and operation, with lists of key/block measurement dictionaries.

## Control Flow
The script expects two log paths. It parses title lines identifying algorithm and encryption/decryption operation, parses either operations-per-period or cycles-per-operation result lines, merges base and new results by list index, and prints tabular differences and averages.

## Dependencies
It depends only on Python 3 `sys` and `re`, plus `tcrypt` dmesg logs matching the expected text patterns.

## Integration Points
The docstring includes a shell workflow using `modprobe tcrypt`, dmesg capture, and this script to compare base/new crypto performance.

## Risks
`merge()` assumes both logs have identical algorithms, operations, and item ordering; missing data will raise errors. The total difference formula is suited to operations but can be misleading for cycles where lower is better. The function name `format` shadows the built-in.

## Test/Build Signals
No build step exists. Validation can use small synthetic logs for both operations and cycles formats, plus real dmesg logs from tcrypt runs.
