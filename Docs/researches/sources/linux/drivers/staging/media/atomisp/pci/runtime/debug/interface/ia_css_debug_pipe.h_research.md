# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/debug/interface/ia_css_debug_pipe.h

## Purpose
Declares internal debug helpers for dumping pipeline graph structure.

## Important APIs/Data Structures
APIs include `ia_css_debug_pipe_graph_dump_prologue()`, `ia_css_debug_pipe_graph_dump_epilogue()`, `ia_css_debug_pipe_graph_dump_stage()`, `ia_css_debug_pipe_graph_dump_sp_raw_copy()`, and `ia_css_debug_pipe_graph_dump_stream_config()`.

## Control Flow
No executable flow. Expected call sequence wraps graph output with prologue/epilogue and emits stages, raw-copy nodes, and stream configuration.

## Dependencies
Includes frame and stream public headers plus `ia_css_pipeline.h` for `struct ia_css_pipeline_stage`.

## Integration Points
Used by debug tooling that renders or logs CSS pipe graphs.

## Risks
Graph dump correctness depends on valid pipeline stage/frame/stream pointers. This header only declares helpers; implementation must handle null or partially built graphs.

## Test/Build Signals
Compile/link validates implementations. Debug tests should compare emitted graph structure for representative pipes.
