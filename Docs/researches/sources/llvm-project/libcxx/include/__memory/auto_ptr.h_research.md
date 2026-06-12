# Research: sources/llvm-project/libcxx/include/__memory/auto_ptr.h

## Purpose
Provides the removed/deprecated `std::auto_ptr` implementation when enabled for older standards or compatibility modes.

## Important APIs/Data Structures
Defines `auto_ptr`, `auto_ptr_ref`, ownership-transfer constructors/assignments, `release`, `reset`, `get`, dereference operators, and comparisons where applicable.

## Control Flow
Copy-like operations transfer ownership by calling `release` on the source. Destruction deletes the owned pointer. `reset` deletes the old pointer when replacing it.

## Dependencies
Uses configuration macros and move/utility support appropriate to deprecated standard modes.

## Integration Points
Exposed through `<memory>` only under standard-version or compatibility gates for legacy source support.

## Risks
Copy transfers are surprising and unsafe compared with `unique_ptr`. Availability gates and deprecation attributes must match standard mode expectations.

## Test/Build Signals
Signals include C++03/C++11/C++17 compatibility, deprecation diagnostics, transfer semantics, reset/release behavior, and disabled-by-default C++20 removed-member builds.
