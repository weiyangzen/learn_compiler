# Research: sources/llvm-project/llvm/include/llvm/CGData/StableFunctionMapRecord.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CGData/StableFunctionMapRecord.h`
- Purpose: serializer/deserializer for `StableFunctionMap`, including a layout tuned for lazy loading.
- Important symbols: documented binary layout; static `serialize` and `deserializeEntry`; instance methods `serialize`, `deserialize`, `lazyDeserialize`, YAML variants, `finalize`, `merge`, `setReadStableFunctionMapNames`.
- Dependencies/integration: works with `CGDataPatchItem`, raw streams, YAML, and the function-map lazy-loading internals.
- Risks/study notes: format splits fixed-size metadata from variable-size operand-hash blobs to enable per-entry deferred reads; optional skipping of function/module names is version-sensitive and affects memory footprint vs diagnostics.
