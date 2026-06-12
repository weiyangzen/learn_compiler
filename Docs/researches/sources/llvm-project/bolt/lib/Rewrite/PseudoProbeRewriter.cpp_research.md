# Research: sources/llvm-project/bolt/lib/Rewrite/PseudoProbeRewriter.cpp

## Purpose

`PseudoProbeRewriter.cpp` preserves and rewrites LLVM pseudo probe metadata after BOLT changes code layout. It decodes `.pseudo_probe_desc` and `.pseudo_probe`, associates probe GUIDs with `BinaryFunction` objects, translates probe addresses to output addresses, handles duplicated call probes, and re-encodes the `.pseudo_probe` section.

## Important APIs and Data Structures

- `PseudoProbeRewriter final : MetadataRewriter` implements `preCFGInitializer()` and `postEmitFinalizer()`.
- `MCPseudoProbeDecoder` owns decoded GUID descriptions, address-to-probe mappings, inline trees, and injected probes.
- `PseudoProbeDescSection` and `PseudoProbeSection` hold `.pseudo_probe_desc` and `.pseudo_probe`.
- `parsePseudoProbe(bool ProfiledOnly)` builds decoder maps and sets function GUIDs.
- `updatePseudoProbes()` translates decoded probe addresses through BOLT output layout.
- `encodePseudoProbes()` writes the updated probe stream.
- Command-line options include `--print-pseudo-probes`, `ProfileWritePseudoProbes`, and `StaleMatchingWithPseudoProbes`.

## Control Flow

In the pre-CFG phase, pseudo probes are parsed only when profile writing or stale matching asks for them. `parsePseudoProbe()` requires both pseudo probe sections; if both are missing, it quietly returns, but if only one is missing it warns. It builds the GUID-to-function description map, constructs a GUID filter and function-start map from all BOLT functions and their restored/common names, then decodes probes. Matching GUIDs are recorded back on `BinaryFunction` objects.

In the post-emit phase, the rewriter reparses probes unless stale matching already needed the earlier parse, then calls `updatePseudoProbes()`. Each decoded probe's input address is mapped to a containing function. Removed functions and removed blocks are represented by setting the probe address to `INT64_MAX`. Block probes move to the output basic block start. Call probes use `BC.getIOAddressMap().lookupAll()` so indirect call promotion or duplication can inject additional probes for multiple output addresses.

`encodePseudoProbes()` serializes the inline tree depth-first. It emits GUIDs, probe counts, child counts, ULEB/SLEB encoded indices and deltas, skips deleted probes, includes injected probes, and finally registers an updated `.pseudo_probe` section.

## Dependencies

The file depends on `BinaryFunction`, `BinaryBasicBlock`, `BinaryContext` pseudo probe decoder storage, name restoration utilities, LLVM IR GUID computation, `MCPseudoProbe` data structures, command-line options, endian helpers, and LEB128 encoding.

## Integration Points

The rewriter integrates with profile writing and stale profile matching by providing a shared decoder through `BC.setPseudoProbeDecoder()`. It consumes function profile availability and output address maps from the main rewrite pipeline, and it publishes the rewritten `.pseudo_probe` as a `BinaryContext` section update.

## Risks

Missing or half-present pseudo probe sections produce warnings but do not fail, which may hide incomplete metadata. Deleted probes use `INT64_MAX` as a sentinel, so encoding logic must consistently skip that value. Address translation assumes the first output range for a block probe is the right probe location. Call probe duplication depends on the input-output address map being complete after emission. The encoder preserves a specific pseudo probe binary format and must maintain ordering, delta encoding, and inline tree semantics exactly.

## Test and Build Signals

Tests should include binaries with no pseudo probes, only one pseudo probe section, profiled-only parsing, stale matching, block probes in reordered blocks, deleted blocks, duplicated call probes, and encoded output that can be decoded again. Runtime signals include optional `--print-pseudo-probes` decode, address-conversion, and encoded-probe reports. Build signals include compatibility with `MCPseudoProbeDecoder` and LEB128 support.
