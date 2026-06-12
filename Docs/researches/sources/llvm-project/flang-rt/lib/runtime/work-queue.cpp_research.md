# Research: sources/llvm-project/flang-rt/lib/runtime/work-queue.cpp

## Purpose
Implements the runtime `WorkQueue`, a small ticket scheduler for deferred or multi-step runtime work. Tickets are stored in a linked list and repeatedly advanced until they complete, request continuation, or fail.

## Important APIs/data structures
The important methods are `Ticket::Continue`, `WorkQueue::StartTicket`, `WorkQueue::Run`, `WorkQueue::Stop`, and the destructor. The queue uses `TicketList` nodes, active `first_`/`last_` pointers, a `firstFree_` freelist, `insertAfter_` insertion cursor, and `anyDynamicAllocation_` to decide cleanup work.

## Control flow
`StartTicket` obtains a node from the freelist or allocates one, inserts it after the active insertion point or at the tail, and resets the ticket's begun flag. `Run` processes from `last_`, sets `insertAfter_` so nested work is inserted predictably, calls `Ticket::Continue`, returns completed nodes to the freelist on `StatOk`, keeps nodes on `StatContinue`, and stops on other status. `Stop` moves all active nodes to the free list.

## Dependencies
Depends on work-queue declarations, runtime environment, memory allocation helpers, type info, and `common::visit`. Debug printing uses `executionEnvironment.internalDebugging` when enabled.

## Integration points
Integrated with runtime operations that express progress as ticket alternatives in a variant. Status codes such as `StatOk` and `StatContinue` drive scheduling semantics.

## Risks
Ordering is subtle because the queue runs from the tail and allows nested ticket insertion. Manual allocation and freelist reuse require correct static/dynamic node tracking.

## Test/build signals
No direct listed unit test targets this file, so signals are indirect through runtime features that use `WorkQueue`. Device compilation disables debug-output code paths.
