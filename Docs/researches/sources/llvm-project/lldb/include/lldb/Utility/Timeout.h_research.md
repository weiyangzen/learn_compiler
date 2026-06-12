# Research: sources/llvm-project/lldb/include/lldb/Utility/Timeout.h

## Purpose
Defines a typed optional timeout wrapper over `std::chrono::duration<int64_t, Ratio>` so APIs can distinguish finite durations from "no timeout".

## Important APIs/Data Structures
`Timeout<Ratio>` derives from `std::optional<std::chrono::duration<int64_t, Ratio>>`. It exposes optional constructors and specializes LLVM's `format_provider` for printing.

## Control Flow
Callers construct empty or duration-bearing timeouts, pass them through APIs, and formatting code prints either a duration or the absence of one according to the provider implementation.

## Dependencies
Depends on LLVM chrono and format providers, plus `<optional>`.

## Integration Points
Used by LLDB APIs that need optional wait limits without sentinel integer values, especially process, event, and communication code.

## Risks
Inheritance from `std::optional` is intentionally lightweight but exposes optional's full surface. Ratio mismatches can cause subtle unit expectations. Formatting behavior must stay aligned with LLVM's chrono support.

## Test/Build Signals
Tests should compile different ratios, exercise empty vs finite formatting, and verify conversions at API boundaries.
