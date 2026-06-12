# Research: sources/linux/security/selinux/ss/mls.c

## Purpose

This file implements Multi-Level Security policy behavior for SELinux. It serializes/deserializes MLS context strings, validates MLS levels/ranges, computes MLS ranges for new SIDs, converts ranges across policies, sets user login ranges, and translates MLS data to/from NetLabel.

## Important APIs/Data Structures

- String APIs: `mls_compute_context_len()`, `mls_sid_to_context()`, `mls_context_to_sid()`, and `mls_from_string()`.
- Validation APIs: `mls_level_isvalid()`, `mls_range_isvalid()`, and `mls_context_isvalid()`.
- Mutation/conversion APIs: `mls_range_set()`, `mls_setup_user_range()`, `mls_convert_context()`, and `mls_compute_sid()`.
- NetLabel APIs: `mls_export_netlbl_lvl()`, `mls_import_netlbl_lvl()`, `mls_export_netlbl_cat()`, and `mls_import_netlbl_cat()`.

## Control Flow

If MLS is disabled, most operations return success or no string contribution, while parsing rejects unexpected MLS fields unless used for xattr upgrade cases. String rendering emits `:sensitivity[:categories][-high]` and compresses contiguous categories with range syntax. Parsing splits low/high ranges, sensitivity/category fields, and category ranges in place, then populates ebitmaps. Validation checks sensitivity bounds, category authorization for the sensitivity, high dominating low, and user authorization. New SID computation first checks range-transition rules, then class default range policy, then falls back to source low/full range according to transition/change/member semantics.

## Dependencies

The file depends on policydb symbol tables and range-transition lookup, sidtab default context lookup, ebitmap category operations, services definitions for default range constants, and NetLabel when enabled.

## Integration Points

Context-to-SID and SID-to-context security-server APIs call this file when policies enable MLS. NetLabel conversion uses MLS low level/categories for packet labels. User context setup uses MLS range constraints during login/session context generation.

## Risks

`mls_context_to_sid()` mutates the input string by inserting NULs; callers must pass a writable copy. Category range parsing must reject reversed ranges and unknown symbols. NetLabel import copies the low category bitmap structure into the high category by `memcpy`, transferring ownership semantics carefully; callers must not independently initialize the destination high bitmap before import without cleanup discipline.

## Test/Build Signals

Tests should cover disabled MLS parsing behavior, single-level and range strings, category ranges, invalid levels/categories, user range authorization, range-transition defaults including `DEFAULT_GLBLUB`, policy conversion across renamed/missing symbols, and NetLabel import/export.
