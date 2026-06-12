# Research: sources/llvm-project/libcxx/include/__stop_token/intrusive_list_view.h

## Purpose
Provides a non-owning intrusive doubly linked list view for stop-token callback nodes.

## Important APIs/Data Structures
`__intrusive_node_base<_Derived>` supplies `__next_` and `__prev_`. `__intrusive_list_view<_Node>` stores only `__head_` and provides `__empty`, `__push_front`, `__pop_front`, `__remove`, and `__is_head`.

## Control Flow
`__push_front` links a node at the head and repairs the old head's previous pointer. `__pop_front` advances the head and clears the new head's previous pointer. `__remove` either bypasses a node with a previous pointer or asserts that a prev-less node is the head and pops it.

## Dependencies
Uses libc++ config and assertion macros; no allocator or ownership dependency exists.

## Integration Points
`__stop_callback_base` derives from the node base, and `__stop_state` uses `__intrusive_list_view<__stop_callback_base>` for registered callbacks.

## Risks
The list does not own nodes and does not clear all detached node links, so callers must coordinate lifetime and synchronization. `__remove` assumes the node is currently in the list unless a stop request has already popped it.

## Test/Build Signals
Available in C++20 and later. Tests should cover push/pop/remove head/remove middle, empty state, previous pointer maintenance, and assertions for removing an invalid prev-less non-head node.
