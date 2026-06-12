# Research: sources/llvm-project/libcxx/include/__stop_token/stop_callback.h

## Purpose
Implements `std::stop_callback`, registering a callable to run when an associated stop state receives a stop request.

## Important APIs/Data Structures
`stop_callback<_Callback>` privately derives from `__stop_callback_base`, stores `_Callback __callback_`, and holds `__intrusive_shared_ptr<__stop_state> __state_` while registered. It exposes `callback_type` and deletes copy/move operations.

## Control Flow
Construction builds the base with a trampoline that invokes the stored callback, then tries `__state->__add_callback(this)`. If registration succeeds, it keeps the state pointer; otherwise the callback may already have run synchronously or be impossible. Destruction removes the callback if still registered.

## Dependencies
Depends on stop-token internals, `__stop_state`, intrusive shared pointer, construction/invocation/destruction concepts, noexcept traits, and utility forwarding.

## Integration Points
Constructs from `const stop_token&` or `stop_token&&`. `__stop_state` invokes and removes the base node through intrusive list operations.

## Risks
Callbacks can destroy their own `stop_callback`, so `__stop_state` includes destroyed/completed coordination. The trampoline forwards the stored callback and is intended for single invocation only. Registration races with `request_stop` are the core correctness area.

## Test/Build Signals
Available only in C++20 with threads enabled. Tests should cover immediate invocation after stop requested, normal deferred invocation, destructor removal, self-destroying callback, non-copyability, CTAD, and concurrent request/destruction synchronization.
