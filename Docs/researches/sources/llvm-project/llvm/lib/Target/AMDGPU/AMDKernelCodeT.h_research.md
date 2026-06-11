# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDKernelCodeT.h

Source group: `group-006445-5e2797bc06fc`
Grouped report: `Docs/researches/groups/group-006445-5e2797bc06fc_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDKernelCodeT.h`
Purpose: ABI-style header defining AMD GPU kernel code object metadata, control-directive payloads, and packed property bits used to describe how a kernel must be launched and what hardware/runtime state it expects. The file is documentation-heavy because the struct layout itself is part of the contract.

Important symbols/configuration:
- `amd_code_version_t` with `AMD_CODE_VERSION_MAJOR = 0`, `AMD_CODE_VERSION_MINOR = 1` establishes versioning for `amd_*_code_t` layouts and explicitly requires minor-version backward compatibility.
- `AMD_HSA_BITS_SET` / `AMD_HSA_BITS_GET` are the local packed-bit helpers for fields described by `*_SHIFT` and mask constants.
- `amd_element_byte_size_t` encodes valid private-memory swizzle element sizes (`2/4/8/16` bytes).
- `amd_code_property_mask_t` defines the packed `code_properties` ABI: SGPR enables, wave32 flag, ordered append, private element size, pointer width, dynamic callstack, debug, XNACK, and reserved regions that must remain zero.
- `hsa_ext_control_directives_t` is a fixed-layout control block for finalizer/runtime policy knobs such as exception modes, max dynamic group size, required grid/workgroup sizes, required dimensions, plus a large reserved tail.
- `amd_kernel_code_t` is the main descriptor. Key fields include machine versioning, entry/prefetch offsets, `compute_pgm_resource_registers`, `code_properties`, segment sizes, register counts, reserved register windows, alignments, wavefront size, runtime symbol pointer, and raw `control_directives[16]`.

Dependencies:
- Only `<cstdint>` is included; all HSA/AMD-facing scalar types are reintroduced locally as typedefs (`hsa_dim3_t`, `hsa_ext_*`, `amd_code_property32_t`, etc.).
- The file depends on comments rather than C bitfields for ABI definition, avoiding implementation-defined layout.
- Hardware/runtime register names in comments (`COMPUTE_PGM_RSRC*`, `SH_MEM_CONFIG`, `SH_STATIC_MEM_CONFIG`, CP/SPI behavior) are conceptual dependencies that explain how these fields map onto dispatch setup.

Integration role:
- This header sits at the boundary between LLVM AMDGPU code generation metadata and the runtime/hardware launch contract.
- `amd_kernel_code_t` appears intended to be emitted or consumed as a binary descriptor that GPU command processor / shader interfaces use to initialize SGPRs, VGPRs, scratch/private memory state, kernarg access, and occupancy-relevant resource settings.
- The comments make clear that `code_properties` and register counts are not just compiler hints; they drive concrete hardware programming and dispatch legality.

Risks:
- ABI fragility is high: field order, sizes, signedness, and reserved bytes are semantically important. Any change here can break binary compatibility.
- `AMD_HSA_BITS_SET` uses `1 << ...`; if reused with wider masks or larger shifts, integer promotion/overflow risks exist. In this file’s current 32-bit property usage it is probably intentional, but it is not a generic safe bit utility.
- Many fields have “must be 0” or cross-field consistency rules (`IS_PTR64`, element size, reserved bits, debug-only SGPR fields). Invalid combinations could produce silently wrong launch metadata.
- The comments document dense SGPR/VGPR numbering and a hard “up to 16 user SGPRs” cap; code constructing descriptors must honor that limit exactly.
- No packing/static assertions are visible here, so layout correctness relies on the chosen fixed-width types and the compiler’s normal struct layout matching the intended ABI.

Study notes:
- Read this as a binary schema, not ordinary C++ data modeling.
- The most important learning path is `amd_kernel_code_t.code_properties` plus the SGPR/VGPR initialization rules in the comments; those explain how compiler-emitted metadata turns into initial register state.
- `control_directives[16]` in `amd_kernel_code_t` is notable beside `hsa_ext_control_directives_t`: follow uses elsewhere to see whether LLVM stores the directive block verbatim, reinterprets it, or uses a legacy encoding.
- If continuing research, trace all writers/readers of `amd_kernel_code_t` and `AMD_HSA_BITS_*` to see where these descriptors are serialized, validated, or translated into assembler directives.
