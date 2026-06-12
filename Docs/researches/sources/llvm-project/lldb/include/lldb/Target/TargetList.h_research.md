# Research: sources/llvm-project/lldb/include/lldb/Target/TargetList.h

## Purpose

`TargetList.h` defines the debugger-owned collection of targets, providing centralized creation, deletion, selection, lookup, iteration, and asynchronous interrupt/signal routing.

## Important APIs and Data Structures

- `TargetList` derives from `Broadcaster` and broadcasts `eBroadcastBitInterrupt`.
- The collection is a `std::vector<lldb::TargetSP>` exposed through `LockingAdaptedIterable`.
- `CreateTarget` overloads create targets from executable/triple/platform options or from an explicit architecture/platform.
- Lookup APIs find targets by index, executable and architecture, process ID, process pointer, globally unique ID, or raw target pointer.
- Selection APIs set and get the selected target by index or shared pointer.
- Process-control helpers include `SendAsyncInterrupt` and `SignalIfRunning`.
- Private state tracks active targets, in-process target creation, a recursive mutex, and selected target index.

## Control Flow

Clients ask the debugger's `TargetList` to create a target. Static internal creation helpers build the target without directly mutating list state, then list mutation methods register and optionally select the new target under the mutex. Deletion removes the shared pointer from the list. Interrupt and signal helpers locate one target by PID or iterate all targets when no PID is specified.

## Dependencies

The header depends on `Target.h`, `Broadcaster`, `Iterable`, mutexes, vectors, unordered sets, debugger/platform/arch/file-spec types, and LLDB process/target shared pointers.

## Integration Points

`Debugger` owns and friends `TargetList`. Global signal or async interrupt paths can use the list to find the correct process. `Target` construction is intentionally centralized so targets can be tracked, selected, and broadcast consistently.

## Risks

Creation helpers must avoid holding the target-list mutex while callbacks can re-enter target creation or module lookup. Selected-target indices can become invalid if deletion is mishandled. In-process target tracking is a narrow concurrency guard; misuse can expose partially added targets.

## Test/Build Signals

Build signals include debugger and target creation code compiling. Runtime signals include creating targets with triples or explicit platforms, deleting selected and non-selected targets, lookup by PID and globally unique ID, iteration under lock, async interrupt delivery to one/all processes, and no re-entrant deadlock during target creation.
