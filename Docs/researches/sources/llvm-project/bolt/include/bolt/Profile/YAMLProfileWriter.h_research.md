# Research: sources/llvm-project/bolt/include/bolt/Profile/YAMLProfileWriter.h

## Purpose

`YAMLProfileWriter.h` declares BOLT's YAML profile emitter. It converts in-memory `BinaryFunction` profile data, branch/call counts, address-translation information, and pseudo-probe inline-tree metadata into the schema defined by `ProfileYAMLMapping.h`.

## Important APIs and Data Structures

- `YAMLProfileWriter` is constructed with an output filename and owns a `raw_fd_ostream`.
- `writeProfile(const RewriteInstance &RI)` emits the profile for a rewrite instance.
- `InlineTreeMapTy` maps binary inline-tree nodes to emitted profile node ids.
- `InlineTreeDesc` stores GUID and hash index maps used to compress pseudo-probe descriptors.
- `convertBFInlineTree()`, `convertPseudoProbeDesc()`, and `convert()` transform decoder/function state into YAML profile structures.
- `setCSIDestination()` resolves a call-site target symbol into YAML destination fields and optionally uses `BoltAddressTranslation`.
- `BlockProbeCtx` groups block and call probes before finalizing a YAML basic-block profile.

## Control Flow

The writer opens the output stream, converts global pseudo-probe descriptors, walks functions from the `RewriteInstance`, and creates `BinaryFunctionProfile` records. For each function it can emit inline-tree records, basic-block records, successor/callsite data, and translated destination ids. `BlockProbeCtx` accumulates probe data while visiting instructions or blocks, then writes the grouped probes into `BinaryBasicBlockProfile`.

## Dependencies

The header depends on the YAML profile schema, `raw_ostream`, `BinaryFunction`, `BinaryContext`, `RewriteInstance`, `BoltAddressTranslation`, `MCSymbol`, pseudo-probe decoder types, and LLVM dense maps.

## Integration Points

The writer is used by BOLT/profile tooling when producing YAML profiles for later optimization. Its output is consumed by `YAMLProfileReader`. Address translation lets profiles generated from rewritten binaries remain meaningful for the original binary.

## Risks

Destination resolution must agree with reader expectations for function ids and discriminators. Pseudo-probe descriptor compression requires stable GUID/hash indexing; mismatches will corrupt inline attribution. Call-site offsets and translated addresses must be computed consistently with the binary layout or later profile matching will fail.

## Test and Build Signals

Build signals include successful compilation of the profile writer and pseudo-probe support. Behavioral signals include YAML round-trip tests, profiles with and without BAT, correct call-site destination ids, stable inline-tree emission, block probe grouping, indirect-call preservation, and reader acceptance of generated profiles.
