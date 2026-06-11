# Research: sources/llvm-project/llvm/include/llvm/TargetParser/ARMTargetParser.def

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/ARMTargetParser.def`
- Purpose: X-macro dataset for ARM FPUs, architectures, extension names, HWDiv spellings, and CPU defaults.
- Important symbols: `ARM_FPU`, `ARM_ARCH`, `ARM_ARCH_EXT_NAME`, `ARM_HW_DIV_NAME`, `ARM_CPU_NAME` tables covering canonical spellings, default FPUs, base extension masks, and CPU-specific defaults.
- Dependencies: re-included multiple times by `ARMTargetParser.h` to build enums and constexpr tables.
- Integration role: centralized data source for ARM parsing logic, build attributes, architecture-to-feature translation, and default CPU/FPU/ext selection.
- Risks/study notes: no include guard by design. Many entries encode policy, not just naming, such as default FPUs/extensions for each CPU and evolving Armv8/Armv9 base extension sets. Because it is macro-driven data, mistakes here silently affect multiple generated tables.
