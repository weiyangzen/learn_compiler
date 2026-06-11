# Research: sources/llvm-project/llvm/lib/Analysis/models/seedEmbeddingVocab75D.json

Source group: `group-006262-a59f8f66afc3`
Grouped report: `Docs/researches/groups/group-006262-a59f8f66afc3_research.md`

## `sources/llvm-project/llvm/lib/Analysis/models/seedEmbeddingVocab75D.json`
- Purpose: static seed vocabulary of learned-looking embeddings for ML analysis; visible top-level groups are `"Opcodes"`, `"Types"`, and `"Arguments"`.
- Important symbols/configuration: each token maps to a fixed-length numeric vector; the filename indicates 75-dimensional embeddings, and the visible entries are consistent with dense float arrays for LLVM IR concepts like `Add`, `Load`, `VectorTy`, and `Constant`.
- Dependencies: data-only artifact, but its schema clearly assumes a consumer that indexes by exact token strings and expects consistent embedding width across all categories.
- Integration role: likely bootstraps or featurizes LLVM IR entities for an ML pipeline by providing stable initial embeddings for opcode/type/argument classes.
- Risks: schema is implicit rather than self-describing beyond key names and filename; manual edits can easily break dimensional consistency; token coverage is closed-world and will stale as IR vocabulary evolves.
- Study notes: treat this as ABI-relevant model data rather than casual configuration: exact keys, category names, and vector lengths are the important contract, not the individual float values.
