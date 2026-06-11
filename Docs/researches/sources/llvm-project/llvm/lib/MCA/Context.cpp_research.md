# Research: sources/llvm-project/llvm/lib/MCA/Context.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Context.cpp`
- Purpose: builds the default llvm-mca pipeline and owns backend hardware units. It switches between out-of-order and in-order topologies based on `MCSchedModel::isOutOfOrder()`.
- Important symbols: `Context::createDefaultPipeline`, `createInOrderPipeline`, `PipelineOptions`; hardware units `RetireControlUnit`, `RegisterFile`, `LSUnit`, `Scheduler`; stages `EntryStage`, `DispatchStage`, `ExecuteStage`, `RetireStage`, optional `MicroOpQueueStage`, or `InOrderIssueStage`.
- Dependencies/integration: consumes `STI`, `MRI`, `SourceMgr`, and `CustomBehaviour`; passes owned units into `Context` via `addHardwareUnit`, then wires stage order explicitly.
- Risks/study notes: `CustomBehaviour &CB` is unused in the out-of-order constructor path here, so custom hazard logic appears in-order-only from this subset. Queue sizes and dispatch widths come straight from `PipelineOptions`, so zero values rely on downstream stage defaults.
