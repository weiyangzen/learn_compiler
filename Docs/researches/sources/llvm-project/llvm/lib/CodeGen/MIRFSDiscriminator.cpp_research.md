# Research: sources/llvm-project/llvm/lib/CodeGen/MIRFSDiscriminator.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRFSDiscriminator.cpp`
- Purpose: machine-function pass that adds flow-sensitive discriminators into instruction debug locations for profiling/sample correlation.
- Important symbols/configuration: global option `improved-fs-discriminator`, `MIRAddFSDiscriminators::runOnMachineFunction`, `getCallStackHashV0`, `getCallStackHash`, use of `LowBit`/`HighBit`/`FSDiscriminatorPass`, pseudo-probe-aware behavior.
- Dependencies: debug metadata (`DILocation`), pseudo-probe metadata, sample-profile utilities, CFG iteration over machine instructions, discriminator encoding helpers declared elsewhere.
- Integration role: augments MIR debug locations so same source line in different control-flow contexts gets distinguishable discriminators, improving profiling precision.
- Risks: encoding space is bounded by discriminator bit ranges; collisions/encoding failures are possible and explicitly logged/skipped. Behavior differs materially between old and improved modes.
- Study notes: the pass keys uniqueness on `(filename, line/probe-id, existing discriminator, call-stack hash)` and assigns per-BB variants only when duplicates appear across blocks.
