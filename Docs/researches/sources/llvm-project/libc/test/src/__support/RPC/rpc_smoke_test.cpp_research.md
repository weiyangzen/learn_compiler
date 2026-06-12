# Research: sources/llvm-project/libc/test/src/__support/RPC/rpc_smoke_test.cpp

## Purpose
This file smoke-tests the shared-memory RPC `Process` abstraction for two peers with opposite inbox/outbox orientation.

## Important APIs/Data Structures
It uses `rpc::Process<false>` and `rpc::Process<true>` as peer process types, static offset helpers `inbox_offset`, `outbox_offset`, `allocation_size`, and runtime methods `try_lock`, `unlock`, `load_inbox`, `load_outbox`, `invert_outbox`, `buffer_unavailable`, and `wait_for_ownership`. A statically aligned buffer of computed allocation size backs both processes.

## Control Flow
Static assertions first verify that one process's inbox maps to the other process's outbox. The test constructs both processes over the same buffer, locks the same port/lane from both sides, checks initial zero state, toggles ProcA's outbox, observes ownership become available for ProcB, waits for ownership, and unlocks both sides.

## Dependencies
It depends on `src/__support/RPC/rpc.h` and the unit test framework.

## Integration Points
The RPC support is used by libc runtimes needing bidirectional communication over shared memory. This test validates the most basic buffer ownership handshake across the two template orientations.

## Risks
It is a smoke test only: it does not transfer payloads, exercise multiple lanes or ports, test contention, or validate cross-thread/process memory ordering. `wait_for_ownership` is used only in a state that should terminate immediately.

## Test/Build Signals
Passing indicates the RPC layout offsets, local locks, state loads, outbox inversion, and ownership predicate work for a minimal two-peer setup.
