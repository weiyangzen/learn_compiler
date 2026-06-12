# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepRange.cpp

## Purpose
`ThreadPlanStepRange.cpp` provides the shared base implementation for range-based stepping plans. It stores address ranges, detects whether the PC remains in range or symbol, compares stack frames, manages fast-step next-branch breakpoints, and owns common completion logic.

## Important APIs and data structures
- `ThreadPlanStepRange` derives from `ThreadPlan`.
- `m_address_ranges` stores the ranges being stepped through; `m_instruction_ranges` caches disassembly per range.
- `m_addr_context` captures the original symbol context.
- `m_stack_id` and `m_parent_stack_id` preserve the starting frame relationship.
- `m_next_branch_bp_sp`, `m_found_calls`, and `m_use_fast_step` implement run-to-next-branch acceleration.
- `CompareCurrentFrameToStartFrame()` returns `FrameComparison` values used by derived plans.

## Control flow
Construction records the initial range and stack IDs. `DidPush()` tries to set a next-branch breakpoint immediately. `InRange()` checks current PC membership and can extend ranges for the same source line, line-zero entries, or mid-line debug-info anomalies. `GetInstructionsForAddress()` lazily disassembles a range and maps the PC to an instruction index. `SetNextBranchBreakpoint()` locates the next branch or end-of-range instruction, creates an internal breakpoint, assigns the thread ID, and optionally sets preferred line-entry data for virtual inline stacks. `NextRangeBreakpointExplainsStop()` decides whether a breakpoint stop is internal-only or overlaps a user breakpoint. `MischiefManaged()` completes when no child plans remain and the PC/frame state says the range is done.

## Dependencies
The file uses `BreakpointLocation`, `BreakpointSite`, `Disassembler`, `Function`, `Symbol`, `ExecutionContext`, `Process`, `RegisterContext`, `StopInfo`, `Target`, `Thread`, `ThreadPlanRunToAddress`, `AddressRange`, `LineEntry`, and logging utilities.

## Integration points
Derived plans such as step-over-range and step-in-range share this implementation. It integrates with target setting `GetUseFastStepping()`, target breakpoint creation/removal, architecture disassembly plugins, and thread-plan lifecycle methods. Its stop-report vote is `eVoteYes` only after completion.

## Risks
Fast stepping can fail if disassembly is unavailable, if the current PC is not exactly at an instruction boundary, or if hardware breakpoints cannot resolve. Range extension based on line-table heuristics can hide debug-info problems but may also keep stepping longer than expected. The logic for preferred line entries in inline stacks assumes that same-address inline parents should report the topmost call site.

## Test/build signals
Tests should exercise range membership, same-line multi-range extension, fast stepping to next branch, fallback to instruction stepping, user breakpoint overlap, zero-size ranges, inline preferred line entries, and stale-plan behavior after stepping out. Build coverage requires Target, Breakpoint, Symbol, and disassembler components.
