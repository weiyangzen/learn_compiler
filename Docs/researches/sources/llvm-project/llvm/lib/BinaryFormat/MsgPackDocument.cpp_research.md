# Research: sources/llvm-project/llvm/lib/BinaryFormat/MsgPackDocument.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/MsgPackDocument.cpp`
- Purpose: in-memory MsgPack DOM implementation with mutation, deep-copy, read-from-blob, and write-to-blob support.
- Important symbols: `DocNode::convertToArray/Map`, `MapDocNode::find` and `operator[]` overloads, `ArrayDocNode::operator[]`, scalar assignment operators, recursive `operator==`, `Document::copyNode`, `Document::readFromBlob`, `Document::writeToBlob`.
- Dependencies: `MsgPackDocument.h`, `MsgPackWriter.h`, `msgpack::Reader`, `SmallVector`, `function_ref`.
- Integration role: shared document abstraction for AMDGPU metadata and YAML bridging; supports low-allocation parsing/editing/serialization compared with older MsgPack types.
- Risks: string nodes may alias source blob memory for the document lifetime; merge callback in `readFromBlob` must preserve container kind invariants; unsupported MsgPack kinds (`Raw`/`Extension`) fail reads; map key/value handling depends on `DocNode` comparison semantics across documents.
- Study notes: `readFromBlob` can accumulate multiple top-level objects into an array when `Multi` is true; `copyNode` forces copy-on-string/binary to detach from the source document.
