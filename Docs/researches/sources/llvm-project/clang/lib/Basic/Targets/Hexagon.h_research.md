# Research: sources/llvm-project/clang/lib/Basic/Targets/Hexagon.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/Hexagon.h`
- Purpose: Declares the Hexagon target-info state and inline behavior for asm constraints, features, CPU handling, and cache-line reporting.
- Important symbols/config: stores CPU string, `HVXVersion`, booleans for HVX widths, IEEE FP, audio, and long-calls; constructor sets data-layout-adjacent ABI properties such as large-array alignment, bitfield alignment, 64-bit atomics, bool width, and bf16 format; inline asm validation accepts HVX vector/predicate registers when enabled.
- Dependencies/integration: uses triple and target options only lightly; major integration points are builtins, macro emission, feature map initialization, and EH data register mapping.
- Risks: constructor leaves many semantics to later feature handling, so calling order matters; `hardwareInterferenceSizes()` depends on parsed CPU revision and assumes known versioning.
- Study notes: the header captures the default Hexagon ABI posture; the `.cpp` layers CPU/HVX specialization on top.
