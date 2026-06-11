# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNProcessors.td

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNProcessors.td`
- TableGen source defining AMDGPU processor models and CPU-name aliases from `generic` through `gfx1310`.
- The important configuration objects are `ProcessorModel<name, SchedModel, FeatureSet>` entries. These bind frontend CPU names to scheduler models such as `SIQuarterSpeedModel`, `SIDPGFX950FullSpeedModel`, `GFX11SpeedModel`, and `GFX1250SpeedModel`, plus feature bundles like `FeatureISAVersion9_0_A.Features`.
- It includes both exact hardware names (`gfx908`, `gfx90a`, `gfx1200`) and marketing/alias names (`tahiti`, `hawaii`, `polaris10`), plus family-generic aggregations (`gfx9-generic`, `gfx10-3-generic`, `gfx12-5-generic`).
- Integration role: these model bindings drive subtarget feature queries and scheduling model selection elsewhere, including hazard-recognizer behavior that is heavily keyed off `GCNSubtarget`.
- Risks/study notes: generic entries are not meant to model a real single device; comments explicitly call out test-only usefulness for some targets. The `gfx1310` entry currently reuses `GFX12SpeedModel`, which is a visible place to watch for later divergence between ISA version and scheduler model.
