# Research: sources/llvm-project/llvm/lib/MC/DXContainerRootSignature.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/MC/DXContainerRootSignature.cpp`
Purpose: serializes DXContainer root signatures, including root parameters, descriptor tables, and static samplers.

Important symbols/configuration:
- `writePlaceholder` and `rewriteOffsetToCurrentByte` implement forward-offset patching inside an in-memory buffer.
- `RootSignatureDesc::computeRootParametersOffset` and `computeStaticSamplersOffset` calculate serialized layout sizes based on version and parameter types.
- `write()` emits a root-signature header, parameter headers with deferred offsets, then parameter payloads and sampler payloads.
- Version gates matter for `RootDescriptor`, `DescriptorRange`, and static sampler layouts.

Dependencies:
- Uses DXContainer RTS0 structs and little-endian stream writers.

Integration role:
- Supports MC DXContainer output by turning structured root-signature descriptions into binary container parts.

Risks:
- Offset math is manual and version-sensitive; `assert(Offset == computeStaticSamplersOffset())` is the main consistency check.
- The writer assumes little-endian serialized format and patches offsets directly into the buffer.

Study notes:
- This file is easiest to understand as a “layout calculator + patching serializer”; offset placeholders are the key mechanism.
