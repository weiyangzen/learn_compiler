# Research: sources/llvm-project/libcxx/include/__stop_token/stop_token.h

## Purpose
Implements `std::stop_token`, the passive handle used to query stop state and register callbacks.

## Important APIs/Data Structures
`stop_token` stores `__intrusive_shared_ptr<__stop_state> __state_`. It provides default/copy/move operations, `swap`, `stop_requested`, `stop_possible`, and equality.

## Control Flow
Default tokens have no state. Query operations return false for null state, otherwise delegate to `__stop_state`. Construction from a state pointer is private and used by `stop_source`.

## Dependencies
Uses `__stop_state`, intrusive shared pointer, and C++20 thread-enabled configuration.

## Integration Points
`stop_source::get_token` creates tokens. `stop_callback` is a friend and accesses the state for registration. Tokens share lifetime ownership but do not increment the stop-source counter.

## Risks
`stop_possible` differs for tokens and sources: a token can become not possible when all sources are gone and no stop was requested. Equality compares shared state pointer identity.

## Test/Build Signals
Available only in C++20 with threads enabled. Tests should cover default token queries, copy/move/swap, equality, stop request visibility, stop_possible after source destruction, and callback construction access.
