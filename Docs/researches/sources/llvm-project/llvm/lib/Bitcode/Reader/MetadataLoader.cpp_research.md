# Research: sources/llvm-project/llvm/lib/Bitcode/Reader/MetadataLoader.cpp

Source group: `group-006265-927ae95403c2`
Grouped report: `Docs/researches/groups/group-006265-927ae95403c2_research.md`

## `sources/llvm-project/llvm/lib/Bitcode/Reader/MetadataLoader.cpp`
- Purpose: implements metadata decoding for LLVM bitcode, including eager parsing, ThinLTO import-time lazy loading, forward-reference handling, metadata attachment parsing, and multiple generations of debug-info upgrade logic.
- Core internal structures are `BitcodeReaderMetadataList`, `PlaceholderQueue`, and `MetadataLoader::MetadataLoaderImpl`.
  `BitcodeReaderMetadataList` stores metadata entries, tracks unresolved forward refs/cycles, and upgrades legacy type references.
  `PlaceholderQueue` defers operands for distinct nodes until referenced metadata is fully loaded and resolved.
  `MetadataLoaderImpl` owns parsing state: `BitstreamCursor`s, metadata indices, `MDKindMap`, upgrade flags, and callbacks into type/value resolution.
- Important configuration knobs are the hidden command-line flags `import-full-type-definitions` and `disable-ondemand-mds-loading`.
  These directly affect ThinLTO import behavior by choosing between eager full-type materialization and on-demand metadata loading.
- Lazy-loading path:
  `lazyLoadModuleMetadataBlock()` scans the metadata block, indexes `METADATA_STRINGS` and metadata record bit positions, eagerly materializes named metadata, and defers unsupported layouts by returning `false`.
  `lazyLoadOneMDString()` and `lazyLoadOneMetadata()` then materialize records on demand.
  `resolveForwardRefsAndPlaceholders()` iteratively loads unresolved temporaries/forward refs, resolves cycles, and flushes placeholders.
- Parsing surface:
  `parseMetadata()` handles whole module/function metadata blocks.
  `parseOneMetadata()` is the large record decoder for nearly all metadata record kinds, including legacy forms such as `METADATA_OLD_FN_NODE`, `METADATA_OLD_NODE`, and old debug encodings.
  `parseMetadataKinds()` and `parseMetadataAttachment()` decode metadata kind tables and instruction/global attachments.
- Important integration points:
  uses `BitcodeReaderValueList` to resolve value references from metadata;
  uses callback bundle `MetadataLoaderCallbacks` to resolve type IDs and optionally rewrite type-bearing metadata;
  mutates `Module`, `Function`, `Instruction`, and `GlobalObject` by attaching parsed metadata directly.
- Debug-info upgrade logic is a major responsibility.
  Visible upgrade paths include old CU-to-subprogram links, conversion of bare `DIGlobalVariable` to `DIGlobalVariableExpression`, relocation of local CU imports/enums into subprogram `retainedNodes`, legacy `dbg.declare` expression cleanup, and `DIExpression` opcode/version normalization.
- Notable correctness machinery:
  `RefsUpperBound` guards invalid forward refs;
  `TrackingMDRef` avoids expensive/correctness-sensitive copies;
  unresolved `MDNode`s are resolved via `resolveCycles()`;
  old type references are temporarily represented with `MDString`/temporary tuples and later RAUW’d.
- Risks:
  very high format complexity and many version-dependent record layouts make off-by-one field bugs likely;
  several lazy-load failures call `report_fatal_error`, so malformed indexed metadata can hard-fail instead of returning recoverable `Error`;
  some comments explicitly note dropped errors or compatibility hacks;
  upgrade behavior mutates IR/debug metadata and is easy to regress across old bitcode formats.
- Study notes:
  start with `parseMetadata()`, then `lazyLoadModuleMetadataBlock()`, `parseOneMetadata()`, and `resolveForwardRefsAndPlaceholders()`;
  track how `NextMetadataNo` and `MDStringRef.size() + GlobalMetadataBitPosIndex.size()` define the ID space;
  pay special attention to `METADATA_COMPOSITE_TYPE`, `METADATA_SUBPROGRAM`, and attachment parsing because they combine lazy loading, upgrades, and cross-object integration.
