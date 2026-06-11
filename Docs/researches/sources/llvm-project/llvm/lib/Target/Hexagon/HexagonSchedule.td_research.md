# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSchedule.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSchedule.td`
Purpose: top-level scheduling-model aggregator defining base bypasses, scalar/HVX functional units, combined CVI units, pseudo itinerary classes, and inclusion order for all generated/dependent schedule fragments. Important configuration is the global unit set (`SLOT0..3`, `SLOT_ENDLOOP`, `CVI_*`) and `HexagonComboFuncsV60`, which models composite HVX resource groups.

Dependencies/integration: includes scalar/HVX dependency itineraries and one per-architecture schedule file from V5 through V81. Study note: this file is the central stitching point for itinerary-based scheduling, so architecture-specific `.td` models below only supply deltas/assemblies rather than redefining the global resource taxonomy.
