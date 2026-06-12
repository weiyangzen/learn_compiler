# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.timezone/time.zone.members/get_info.sys_time.rule_selection.pass.cpp

## Purpose
Ensures `time_zone::get_info` uses the rules from the tzdb snapshot that owns the `time_zone`, not the latest global tzdb after reload.

## Important APIs/Data Structures
`reload_tzdb`, `tzdb::locate_zone`, `time_zone::get_info`, `sys_info`, and chrono calendar helpers.

## Control Flow
Version 1 defines DST starting in March; version 2 changes it to April. The test compares results from `tz_1` and `tz_2`, reloads a version where the zone is absent, confirms current lookup fails, then verifies `tzdb_1` and `tz_1` still use version 1 rules.

## Dependencies
Uses chrono, fstream, filesystem helpers, assertion/concat macros, `test_macros.h`, and `test_tzdb.h`.

## Integration Points
Protects snapshot ownership semantics for timezone objects across tzdb reloads.

## Risks
Assumes held references remain valid while their tzdb snapshots remain in `tzdb_list`. Removing snapshots manually is noted as undefined and not tested.

## Test/Build Signals
C++20/tzdb required. Passing means rule lookup is snapshot-local and not accidentally redirected to the newest database.
