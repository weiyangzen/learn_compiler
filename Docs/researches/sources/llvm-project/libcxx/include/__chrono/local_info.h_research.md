# Research: sources/llvm-project/libcxx/include/__chrono/local_info.h

## Purpose

Defines experimental TZDB result data for mapping local times to system times.

## Important APIs and Data Structures

Provides `struct local_info` with enum values `unique`, `nonexistent`, and `ambiguous`, plus `result`, `first`, and `second` `sys_info` members.

## Control Flow

The struct is passive data populated by timezone lookup code. Consumers inspect `result` to decide whether one, zero, or two system intervals apply.

## Dependencies

Depends on experimental TZDB gates, `sys_info`, and config.

## Integration Points

Used by timezone conversion APIs, local-time exception constructors, formatters, and ostream output.

## Risks

The meaning of `first` and `second` depends on `result`; consumers must not interpret unneeded fields blindly.

## Test/Build Signals

Tests should cover timezone lookups producing all three result states, exception messages, ostream/formatter output, and build gating. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
