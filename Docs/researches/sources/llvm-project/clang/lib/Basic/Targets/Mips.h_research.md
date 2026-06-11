# Research: sources/llvm-project/clang/lib/Basic/Targets/Mips.h

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/Mips.h`
Defines the main `MipsTargetInfo` state machine: ABI setters that mutate type/layout, default CPU/ABI selection from the triple, feature-map initialization, inline-asm constraints, automatic `$1` clobbering, feature parsing, register aliases, and validation entry points. Key configuration fields include `IsMips16`, `IsMicromips`, `FloatABI`, `FPMode`, `DspRev`, `HasMSA`, `NoOddSpreg`, and `ABI`; `handleTargetFeatures` resets and rebuilds most of that state from feature strings. Study notes: the header encodes a deliberate GCC-compatibility divergence by always clobbering `$1`, and several semantics depend on calling `resetDataLayout()`/`setMaxAtomicWidth()` after ABI or feature changes.
