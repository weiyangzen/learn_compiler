# Research: sources/llvm-project/llvm/lib/MC/DXContainerPSVInfo.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/MC/DXContainerPSVInfo.cpp`
Purpose: builds and serializes DXContainer PSV runtime/signature metadata.

Important symbols/configuration:
- `FindSequence` deduplicates repeated index subsequences by scanning an accumulated `uint32_t` buffer.
- `ProcessElementList` populates the DXContainer string table, final signature elements, and shared index buffer.
- `PSVRuntimeInfo::finalize` computes counts, builds string/index tables, assigns name offsets, optionally records entry name, and byte-swaps for big-endian hosts.
- `PSVRuntimeInfo::write` serializes version-dependent runtime info layouts, resources, strings, indices, signature elements, and various mask vectors.
- `Signature::write` emits classic DXBC signature headers/elements plus a sorted string table.

Dependencies:
- Uses DXContainer PSV structs, `StringTableBuilder`, endian stream helpers, and `Triple::EnvironmentType`.

Integration role:
- Feeds DXIL/DXBC container writers with serialized PSV/signature parts used by shader tools and consumers.

Risks:
- Serialization layout depends on PSV version; incorrect version selection changes struct sizes and resource binding records.
- `FindSequence` is O(n*m); fine for small metadata, but it is purely linear scanning.
- `finalize()` must be called before `write()`; this is asserted, not auto-enforced.

Study notes:
- The code separates semantic-name string-table building from final offset patching; read `finalize()` before `write()`.
