# Research: sources/llvm-project/llvm/lib/Frontend/HLSL/CBuffer.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/HLSL/CBuffer.cpp`
- Extracts and manages HLSL constant-buffer metadata from IR modules.
- `getMemberOffsets` inspects a cbuffer handle’s target extension type, expects either `*.CBuffer` or `spirv.VulkanBuffer`, derives the single layout `StructType` parameter, and computes non-padding member offsets via `DataLayout::getStructLayout`.
- `CBufferMetadata::get` reads named metadata `hlsl.cbs`, reconstructs `CBufferMapping` entries from handle/member `GlobalVariable`s, skips optimized-out null operands, and pairs live members with previously computed offsets.
- `eraseFromModule` removes the named metadata node after consumption.
- Risks/study notes: metadata-to-layout correlation assumes metadata operand order matches the filtered non-padding member order; null optimized-out members are tolerated, but layout/type assertions are hard and will fail for unexpected IR shapes.
