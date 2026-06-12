# Research: sources/llvm-project/bolt/include/bolt/Profile/ProfileYAMLMapping.h

## Purpose

`ProfileYAMLMapping.h` defines the YAML schema used to serialize and deserialize BOLT binary profiles. It bridges BOLT profile concepts such as function ids, basic-block ids, branch counts, call-site counts, pseudo probes, inline trees, profile flags, and binary identity into `llvm::yaml` mapping traits.

## Important APIs and Data Structures

- `llvm::yaml::bolt::CallSiteInfo` stores call offset, destination function id, entry discriminator, execution count, misprediction count, pseudo-probe id, indirect-call flag, and inline-tree node.
- `SuccessorInfo`, `PseudoProbeInfo`, and `BinaryBasicBlockProfile` model per-block successors, block probes, hashes, execution counts, event counts, and call sites.
- `InlineTreeNode` stores compressed inline-tree parent deltas, call-site probe ids, GUID indexes, and decoded GUID/hash fields.
- `BinaryFunctionProfile` stores function name, id, hash, execution counts, block profiles, inline tree, and an in-memory `Used` marker for readers.
- `BinaryProfileHeader`, `ProfilePseudoProbeDesc`, and `BinaryProfile` describe the whole profile file.
- YAML traits specialize `MappingTraits`, `ScalarBitSetTraits<PROFILE_PF>`, and `ScalarEnumerationTraits<HashFunction>`.

## Control Flow

This header is declarative: the YAML input/output engine calls each `mapping()` function while reading or writing. Required fields define compatibility-critical data, while optional fields provide defaults for older or smaller profiles. Flow-sequence macros select compact YAML formatting for nested vectors where appropriate.

## Dependencies

The file depends on `BinaryFunction` for profile flag bits, `HashFunction` values, `llvm/Support/YAMLTraits.h`, LLVM hex scalar wrappers, and standard vectors/strings.

## Integration Points

`YAMLProfileReader` consumes these structures when attributing profile data to `BinaryFunction` and `BinaryBasicBlock` objects. `YAMLProfileWriter` emits the same schema from rewritten binaries. The header is the contract between BOLT profile generation, profile aggregation, stale-profile matching, and later optimization passes.

## Risks

Changing field names or required/optional status can break compatibility with existing `.yaml` profiles. Equality operators intentionally ignore some counters and decoded fields; using them as full semantic comparisons would be wrong. Inline-tree deltas and pseudo-probe descriptor indexes must remain synchronized or profile attribution can silently map probes to the wrong inline context.

## Test and Build Signals

Build signals include successful compilation of BOLT profile reader/writer code and YAML trait instantiation. Behavioral signals include round-tripping YAML profiles, reading older profiles with omitted optional fields, preserving profile flags and hash functions, and correctly handling profiles with pseudo probes, inline trees, indirect calls, and memory-event counts.
