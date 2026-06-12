# Research: sources/linux/tools/testing/selftests/tc-testing/tdc_helper.py

## Purpose
Small helper module for categorizing, listing, and displaying TDC test cases.

## Important APIs/Data Structures
Functions include `get_categorized_testlist`, `get_unique_item`, `get_test_categories`, `list_test_cases`, `list_categories`, `print_list`, `print_sll`, and `print_test_case`.

## Control Flow
The helpers operate on in-memory JSON case dictionaries. Category helpers preserve first-seen ordering, list helpers print compact ID/category/name rows, and pretty-print helpers expand command lists and scalar fields.

## Dependencies
No external imports. Input contracts are the TDC JSON keys used by `tdc.py`, especially `id`, `name`, and `category`.

## Integration Points
Called from `tdc.py` when loading cases, filtering categories, listing cases, printing available categories, generating IDs, and showing selected test definitions.

## Risks
The functions assume well-formed test dictionaries and do little defensive validation. Category de-duplication is order-preserving but implemented repeatedly over lists, which is fine for current test sizes but not optimized for very large catalogs.

## Test/Build Signals
No standalone build. Behavior is exercised through `tdc.py -l`, `tdc.py -c`, `tdc.py -s`, and case loading paths.
