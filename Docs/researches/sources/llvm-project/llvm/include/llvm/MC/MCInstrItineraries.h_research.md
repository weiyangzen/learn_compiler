# Research: sources/llvm-project/llvm/include/llvm/MC/MCInstrItineraries.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrItineraries.h`
- Purpose and key symbols: legacy/supplemental scheduling model based on execution stages and operand cycles. `InstrStage` models FU occupancy and overlap, `InstrItinerary` indexes stage/operand tables, and `InstrItineraryData` computes stage latency, operand cycle, forwarding, operand latency, and micro-op counts.
- Integration, risks, study notes: used as scheduling fallback when a full `MCSchedModel` is absent and still relevant to latency queries. The APIs return `std::optional` for missing data, so callers need to distinguish “unknown” from actual cycle counts instead of assuming zero.
