# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/WaitingOnGraphOpReplay.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/WaitingOnGraphOpReplay.h`
- Purpose: text record/replay utilities for `WaitingOnGraph` operations, mainly for debugging, regression capture, and deterministic re-execution.
- Recorder: `WaitingOnGraphOpStreamRecorder` implements `WaitingOnGraph::OpRecorder`, serializing `simplify-and-emit`, `fail`, and `end` records to a `raw_ostream`. It assigns stable integer IDs to containers and per-container element IDs.
- Replay side: `WaitingOnGraphOpReplay` defines `SimplifyAndEmitOp`, `FailOp`, `Op` (`std::variant`), `Replayer`, `OpParser`, and `OpIterator`.
- `Replayer` integration: it keeps separate `Ready` and `Failed` external state maps and feeds them back into `Graph::emit` via the `ExternalState` callback, mirroring how the main graph API expects external ready/failed nodes.
- Parsing API: `readWaitingOnGraphOpsFromBuffer` returns a `fallible_iterator` range; parse errors surface through `llvm::Error`.
- Dependencies: `WaitingOnGraph.h`, `fallible_iterator`, `Error`, `StringRef`, `Twine`, `Expected`, plus standard mutex/variant/optional types.
- Risks/study notes: parser accepts integer container/element IDs only, so custom recorder subclasses must keep emitted format consistent with parser expectations; `OpIterator` copy reparses from `PrevInput`, which is subtle but avoids copying move-only ops.
