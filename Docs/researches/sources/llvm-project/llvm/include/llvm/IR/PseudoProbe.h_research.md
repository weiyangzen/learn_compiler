# Research: sources/llvm-project/llvm/include/llvm/IR/PseudoProbe.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/PseudoProbe.h`

Purpose: declarations and inline helpers for pseudo-probe metadata/discriminator encoding in IR, including extraction and distribution-factor updates.

Important symbols/configuration:
- Metadata key: `PseudoProbeDescMetadataName = "llvm.pseudo_probe_desc"`.
- Enums define reserved IDs, probe kinds (`Block`, `IndirectCall`, `DirectCall`), and attribute bits (`Sentinel`, `HasDiscriminator`).
- `PseudoProbeDwarfDiscriminator` packs probe payload into a 32-bit discriminator layout and extracts index/type/attributes/factor/base discriminator.
- Distribution constants differ by context:
  - `PseudoProbeFullDistributionFactor` is saturated `uint64_t` for block probes.
  - `PseudoProbeDwarfDiscriminator::FullDistributionFactor = 100` for callsites.
- `PseudoProbeDescriptor` holds `(FunctionGUID, FunctionHash)`.
- `PseudoProbe` materializes decoded probe data including float `Factor`.
- External APIs: `extractProbe(const Instruction&)` and `setProbeDistributionFactor(Instruction&, float)`.

Dependencies:
- Only forward-declares `Instruction`; most logic here is local bit packing and standard library types.

Integration role:
- This is the IR-facing contract for pseudo probes used to connect code locations, inlining/splitting, and profile attribution via encoded discriminators and attached metadata.

Risks:
- Bit packing is strict: assertions constrain index/type/flags/factor ranges.
- Comments describe reserved bits and DWARF compatibility behavior; consumers must preserve those conventions exactly.
- The representation mixes integer saturation and float interpretation of distribution factors, so conversion correctness matters.

Study notes:
- The key idea is dual use of DWARF discriminator space for probe payload, with an optional embedded base discriminator for compatibility.
- `Sentinel` probes are placeholders for split-function entry addresses, so not every probe represents ordinary executable behavior.
