# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHSAMetadataStreamer.h

Source group: `group-006432-52a15ba000cb`
Grouped report: `Docs/researches/groups/group-006432-52a15ba000cb_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHSAMetadataStreamer.h`
- Purpose: declares the HSA metadata streaming interface and the versioned MsgPack implementations.
- `MetadataStreamer` is the abstract contract used by backend codegen: `begin`, `emitKernel`, `end`, and `emitTo`, plus protected version/attr/hidden-arg hooks for specialization.
- `MetadataStreamerMsgPackV4` owns the mutable document state: `HSAMetadataDoc` and `DelayedExprs`. It exposes the shared helpers used by all versions for kernel property/arg construction.
- `MetadataStreamerMsgPackV5` overrides only the version number, hidden-arg ABI, and kernel attrs; `MetadataStreamerMsgPackV6` further overrides version and attrs.
- `getRootMetadata()` / `getHSAMetadataRoot()` show the design assumption that the emitted payload is a single mutable MsgPack map rooted at `"amdhsa.*"` keys.
- Study note: the header makes the versioning strategy explicit: most schema generation is inherited, with only ABI/schema deltas overridden per code object version.
