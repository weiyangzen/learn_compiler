# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMProcessors.td

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMProcessors.td`
- Purpose: declares ARM CPU-family features and maps `-mcpu` names to feature bundles and scheduling models.
- Important symbols: `ProcNoItin` helper, family tags like `ProcA5`, `ProcA57`, `ProcM55`, `ProcExynos`, and concrete `Processor`/`ProcessorModel` entries such as `cortex-a9`, `cortex-m33`, `cortex-a57`, `cyclone`, `cortex-r52`.
- Dependencies: architecture feature defs (`ARMv7a`, `ARMv82a`, `ARMv9a`, etc.), per-core scheduler models (`CortexA8Model`, `CortexA57Model`, `SwiftModel`, `CortexM55Model`), and feature flags from elsewhere in the ARM backend.
- Integration role: central backend registry for CPU names, default features, and which scheduling model or old itinerary table each CPU uses.
- Risks and study notes: several entries explicitly reuse “similar/previous” scheduler models, so cost modeling is approximate by design; many modern CPUs use `ProcNoItin`, meaning feature selection is present even when detailed itinerary modeling is absent; the visible `cortex-a510` entry uses `ProcA710`, which is a notable mapping choice worth verifying in surrounding code/history.
