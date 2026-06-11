# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleProfile.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleProfile.h`
- Purpose: declares the sampled-PGO loader pass and exposes a few CLI tuning globals.
- Important symbols: external `cl::opt` values `SampleHotCallSiteThreshold`, `SampleColdCallSiteThreshold`, `ProfileInlineGrowthLimit`, `ProfileInlineLimitMin`, `ProfileInlineLimitMax`, `SortProfiledSCC`; class `SampleProfileLoaderPass`.
- Dependencies/integration: pass constructor accepts profile path, remapping file, LTO phase, virtual FS, and booleans for disabling sample-profile inlining or using flattened profiles.
- Risks/study notes: this header shows the loader is heavily CLI/config driven; pass behavior can vary significantly with profile remapping and flattened-vs-context-sensitive mode.
