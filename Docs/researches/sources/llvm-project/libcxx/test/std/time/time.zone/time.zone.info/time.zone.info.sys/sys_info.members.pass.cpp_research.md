# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.info/time.zone.info.sys/sys_info.members.pass.cpp

## Purpose
Validates `std::chrono::sys_info` public member layout.

## Important APIs/Data Structures
Checks aggregate status and mutable members `begin`, `end`, `offset`, `save`, and `abbrev` with types `sys_seconds`, `sys_seconds`, `seconds`, `minutes`, and `std::string`.

## Control Flow
`main` uses designated initialization to build a `sys_info`, then binds mutable references to each member.

## Dependencies
Requires C++20 and XFAILs missing experimental tzdb. Includes `<chrono>`, `<string>`, and `<type_traits>`.

## Integration Points
`sys_info` is the primary interval descriptor returned by `time_zone::get_info` and embedded in `local_info`.

## Risks
This is a structural test only; it does not validate interval semantics or ordering.

## Test/Build Signals
Passing confirms the Standard-required aggregate member surface is present and mutable.
