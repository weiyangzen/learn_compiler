# Research: sources/llvm-project/llvm/include/llvm/Support/AMDHSAKernelDescriptor.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AMDHSAKernelDescriptor.h`
Purpose: defines the AMDHSA kernel descriptor layout and associated bitfield encodings.

Important symbols/configuration: bitfield macros `AMDHSA_BITS_ENUM_ENTRY`, `AMDHSA_BITS_GET`, `AMDHSA_BITS_SET`; large enum sets for `COMPUTE_PGM_RSRC1/2/3`, kernel code properties, kernarg preload, floating-point modes, and system VGPR workitem IDs. `kernel_descriptor_t` is the 64-byte ABI struct with fixed offsets and `static_assert`s validating size/offsets.

Dependencies: `<cstddef>`, `<cstdint>`.

Integration role: core ABI header for AMDGPU kernel descriptors shared across assembler, disassembler, printer, streamer, and likely runtime-facing code. The warning comment explicitly calls out companion components that must stay in sync.

Risks: ABI-sensitive. The bitfield macros use `1 << WIDTH`, which assumes widths fit the underlying integer expression; current widths do, but this macro style is fragile if widened. Any layout change requires auditing multiple backend tools.

Study notes: start with `kernel_descriptor_t` and offset asserts, then layer in the bitfield enums used to pack resource registers.
