# Research: sources/llvm-project/libcxx/include/__stop_token/stop_source.h

## Purpose
Implements `std::stop_source`, the owner capable of requesting stop on a shared stop state.

## Important APIs/Data Structures
Defines `nostopstate_t` and inline `nostopstate`. `stop_source` stores `__intrusive_shared_ptr<__stop_state> __state_` and increments/decrements the stop-source counter in the state when sources are copied/destroyed.

## Control Flow
Default construction creates a new stop state and increments its source counter. `nostopstate` construction stores null. Copy construction/assignment increments the target source count and decrements the old count. `get_token` returns a `stop_token` sharing the state. `request_stop` delegates to `__stop_state::__request_stop`.

## Dependencies
Uses `__stop_state`, `stop_token`, intrusive shared pointer, move utilities, and thread-enabled C++20 configuration.

## Integration Points
Pairs with `stop_token` and `stop_callback`: sources create tokens, request stop, and keep `stop_possible` true while at least one source remains or stop was already requested.

## Risks
There are two counters with different meanings: intrusive reference count and stop-source count. Incorrect updates can make `stop_possible` lie even if lifetime remains safe. Move operations rely on intrusive pointer defaults and should preserve source counter ownership.

## Test/Build Signals
Available only in C++20 with threads enabled. Tests should cover default and `nostopstate`, copy/move assignment, source counter effects on token `stop_possible`, idempotent `request_stop`, token creation, swap, and equality.
