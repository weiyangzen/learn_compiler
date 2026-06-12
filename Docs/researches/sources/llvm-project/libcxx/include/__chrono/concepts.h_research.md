# Research: sources/llvm-project/libcxx/include/__chrono/concepts.h

## Purpose

Defines internal C++20 concepts for recognizing chrono helper specializations.

## Important APIs and Data Structures

Provides `__is_hh_mm_ss` and `__is_time_point`, both based on `__is_specialization_v`.

## Control Flow

The concepts are compile-time predicates used in constrained formatting/conversion templates.

## Dependencies

Depends on `hh_mm_ss`, `time_point`, config, and `is_specialization`.

## Integration Points

Used by chrono formatting and `convert_to_tm` logic to route time-point and `hh_mm_ss` inputs.

## Risks

False positives or negatives affect overload selection in formatting paths. The concepts intentionally detect template specialization shape rather than semantic clock validity.

## Test/Build Signals

Compile tests should validate positive and negative concept cases, including const/reference handling through call sites. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
