# Research: sources/llvm-project/llvm/lib/Bitcode/Reader/MetadataLoader.h

Source group: `group-006265-927ae95403c2`
Grouped report: `Docs/researches/groups/group-006265-927ae95403c2_research.md`

## `sources/llvm-project/llvm/lib/Bitcode/Reader/MetadataLoader.h`
- Declares `MetadataLoader`, the public reader-side helper that parses module/function metadata blocks, metadata attachments, and metadata kind tables.
- Uses PIMPL via `std::unique_ptr<MetadataLoaderImpl>`, keeping the large parsing implementation private to the `.cpp`.
- `MetadataLoaderCallbacks` is the key integration contract.
  `GetTypeByID` resolves serialized type IDs.
  `GetContainedTypeID` supports type-contained lookup for callback consumers.
  Optional `MDType` allows caller-provided rewriting/inspection of decoded metadata with type context.
- Exposed operations:
  `parseModuleMetadata()`, `parseFunctionMetadata()`, `parseMetadataAttachment()`, `parseMetadataKinds()`, `getMetadataFwdRefOrLoad()`, `lookupSubprogramForFunction()`, `upgradeDebugIntrinsics()`, and TBAA stripping controls.
- Dependencies are intentionally minimal at the header level: forward declarations for IR/bitstream classes and `llvm/Support/Error.h`.
- Integration role: this is the interface consumed by the rest of the bitcode reader to materialize metadata without exposing the internal lazy-load/upgrade machinery.
- Risk/study note: the API surface looks small, but behavior depends heavily on callbacks and on whether parsing is module-level versus function-level; understanding caller obligations around type/value resolution is important.
