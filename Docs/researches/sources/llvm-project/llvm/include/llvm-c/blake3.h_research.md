# Research: sources/llvm-project/llvm/include/llvm-c/blake3.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/blake3.h`
- Purpose: public C interface for LLVM’s vendored BLAKE3 implementation, with `llvm_`-prefixed symbols to avoid clashes.
- Important symbols/config: version/size constants (`LLVM_BLAKE3_VERSION_STRING`, key/out/block/chunk/depth sizes), exposed state structs `llvm_blake3_chunk_state` and `llvm_blake3_hasher`, init/update/finalize/reset functions including keyed and derive-key modes.
- Dependencies/integration: standalone except for `Visibility.h`, `stddef.h`, and `stdint.h`; unlike most files here it is not opaque and exposes concrete state layout.
- Risks/study notes: the header explicitly says the chunk-state struct is a private implementation detail but must remain visible because it is embedded in the hasher struct. That makes binary layout stability relevant for consumers embedding the struct directly.
