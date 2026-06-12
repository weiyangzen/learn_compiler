# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/work-queue.h

## Purpose

`work-queue.h` declares the runtime ticket framework that replaces recursion for derived-type initialization, finalization, destruction, assignment, and descriptor I/O, especially for GPU device support.

## Important APIs/Data Structures

Important APIs include `ImmediateTicketRunner`, `Elementwise`, `Componentwise`, `ComponentsOverElements`, `ElementsOverComponents`, ticket classes for initialize/clone/finalize/destroy/assign/derived assign/descriptor I/O, `Ticket`, and `WorkQueue` with `Begin...()` methods and `Run()`.

## Control Flow

A top-level API starts a ticket, `WorkQueue::Run()` executes the last ticket like a stack, and tickets return `StatContinue` to suspend while nested tickets run. Host builds usually run tickets immediately; device builds force queue execution to avoid recursion.

## Dependencies

It depends on runtime connection, descriptor, stat, type-info, API attributes, optional/variant support, freestanding tools, `Terminator`, `IoStatementState`, and `NonTbpDefinedIoTable`.

## Integration Points

Derived-type lifecycle routines and descriptor I/O implementations use this framework to walk arrays/components consistently while supporting nested finalization, defined assignment, and defined I/O.

## Risks

Each ticket must maintain correct resumption state, phase numbers, descriptors, and component/element indices. Queue allocation has static and dynamic paths. A non-`StatOk` status shuts down the whole queue.

## Test/Build Signals

Build signals include host and device compilation. Tests should cover nested derived assignments, finalization order, componentwise versus elementwise traversal, descriptor I/O with non-TBP tables, dynamic ticket allocation, and error propagation.
