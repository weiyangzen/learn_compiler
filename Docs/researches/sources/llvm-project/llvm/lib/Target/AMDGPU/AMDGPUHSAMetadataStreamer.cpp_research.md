# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHSAMetadataStreamer.cpp

Source group: `group-006432-52a15ba000cb`
Grouped report: `Docs/researches/groups/group-006432-52a15ba000cb_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHSAMetadataStreamer.cpp`
- Purpose: builds AMDHSA kernel metadata documents for AMDGPU code objects, then emits them through `AMDGPUTargetStreamer` as MsgPack-backed YAML-like metadata.
- Important symbols: `getArgumentTypeAlign` normalizes byref vs normal argument typing/alignment; `getEnqueuedBlockSymbolName` resolves the runtime handle symbol for device enqueue; `DumpHSAMetadata` / `VerifyHSAMetadata` are debug CLI switches.
- Core V4 flow: `begin()` initializes `amdhsa.version`, target ID, optional `llvm.printf.fmts`, and kernel array; `emitKernel()` filters to `AMDGPU_KERNEL` / `SPIR_KERNEL`, collects kernel props, name/symbol, language, attrs, args; `end()` optionally dumps/verifies.
- Metadata shaping: `getAccessQualifier`, `getAddressSpaceQualifier`, `getValueKind`, `getTypeName`, and `getWorkGroupDimensions` convert LLVM IR types/attrs/metadata into schema fields like `.value_kind`, `.address_space`, `.vec_type_hint`, `.reqd_workgroup_size`.
- Kernel argument emission is split between visible args and ABI-hidden args. Visible args read function metadata keys such as `kernel_arg_name`, `kernel_arg_type`, `kernel_arg_base_type`, `kernel_arg_access_qual`, `kernel_arg_type_qual`; offsets are manually aligned and advanced.
- Hidden ABI differences are versioned. V4 emits older implicit args like `hidden_global_offset_*`, `hidden_printf_buffer` / `hidden_hostcall_buffer`, queue/completion/multigrid placeholders. V5 rewrites the hidden layout around block counts, group sizes, remainders, reserved gaps, heap/default queue/completion, dynamic LDS, aperture-dependent bases, and optional queue ptr. V6 adds `.cluster_dims`.
- `getHSAKernelProps()` bridges machine-level state into metadata: `GCNSubtarget`, `SIMachineFunctionInfo`, and `SIProgramInfo` provide kernarg sizing, LDS/scratch size, SGPR/VGPR/AGPR counts, spills, wavefront size, WGP mode, dynamic stack, and max workgroup limits. Some fields are delayed via `DelayedMCExprs`.
- Risks/study notes: schema is tightly coupled to code object version and stringly-typed IR metadata names; offset/alignment logic is ABI-sensitive; local-pointer `pointee_align` handling still has a `FIXME`; hidden-arg reserved-byte math in V5 is easy to drift from the actual ABI.
