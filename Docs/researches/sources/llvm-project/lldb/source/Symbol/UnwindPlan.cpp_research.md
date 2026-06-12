# Research: sources/llvm-project/lldb/source/Symbol/UnwindPlan.cpp

## Purpose
Implements the in-memory description of how to recover caller frame state while unwinding. An `UnwindPlan` is a sorted list of rows; each row describes CFA/AFA calculation and register recovery rules at a function offset.

## Important APIs/data structures
`UnwindPlan::Row::AbstractRegisterLocation` stores register rules such as undefined, same, CFA/AFA offset, other register, DWARF expression, or constant. `Row::FAValue` stores frame-address rules. `m_row_list` is ordered by offset, and `m_plan_valid_ranges` bounds where a plan applies.

## Control flow
Register-location setters enforce replacement policy and update `m_register_locations`. `AppendRow` replaces the last row when offsets match; `InsertRow` uses `lower_bound` and optionally replaces an existing row. `GetRowForFunctionOffset` uses `upper_bound` and returns the nearest preceding row. `PlanValidAtAddress` rejects empty plans, row zero without a CFA rule, and addresses outside explicit valid ranges.

## Dependencies
Uses `Thread`, `RegisterContext`, `Process`, `Target`, `AddressRange`, LLDB logging, and LLVM DWARF expression printing for diagnostics.

## Integration points
Consumed by `FuncUnwinders`, `RegisterContextUnwind`, ABI fallback logic, compact/DWARF unwind parsers, and language runtimes that vend special unwind plans.

## Risks
DWARF expression setters do not copy opcode bytes, so source storage must outlive the plan. Invalid row ordering or missing row-zero CFA breaks unwinding. Register kind conversion depends on a live thread register context.

## Test/build signals
Covered by unwind tests, `target modules show-unwind`, exception/signal unwinding, and architecture-specific register recovery checks.
