# Research: sources/llvm-project/bolt/include/bolt/Profile/YAMLProfileReader.h

## Purpose

`YAMLProfileReader.h` declares BOLT's reader for YAML-formatted binary profiles. It owns the profile document, matches profile functions to binary functions, handles stale or renamed profiles, and attributes block, call, branch, event, and pseudo-probe data into the active `BinaryContext`.

## Important APIs and Data Structures

- `YAMLProfileReader` derives from `ProfileReaderBase` and overrides `readProfile()`, `preprocessProfile()`, `hasLocalsWithFileName()`, `mayHaveProfileData()`, and reader identity methods.
- `ProfileLookupMap` maps YAML function ids to `BinaryFunctionProfile` objects.
- `CallGraphMatcher` builds call graphs for binary and YAML functions, computes neighbor hashes, and exposes adjacent-profile and neighbor-hash lookups.
- `InlineTreeNodeMapTy` maps profile inline-tree node ids to `MCDecodedPseudoProbeInlineTree` nodes and implements `matchInlineTrees()`.
- Matching state includes `YamlProfileToFunction`, `ProfiledFunctions`, `LTOCommonNameMap`, `LTOCommonNameFunctionMap`, `ProfileFunctionNames`, `ProfileBFs`, `TopLevelGUIDToInlineTree`, and `BFToProbeMatchSpecs`.

## Control Flow

The reader first identifies YAML input with `isYAML()` and preprocesses the profile. It builds name, id, LTO common-name, hash, call-graph, and pseudo-probe maps, then progressively matches YAML function profiles to `BinaryFunction` instances. Matched pairs are recorded by `matchProfileToFunction()`, which marks the YAML profile as used and prevents duplicate binary assignments. Profile parsing then populates per-function data, with stale-profile inference available when direct block matching is not sufficient.

## Dependencies

The file depends on `ProfileReaderBase`, `ProfileYAMLMapping.h`, `BinaryContext`, `BinaryFunction`, pseudo-probe decoder types, LLVM ADT containers, `StringMap`, `StringSet`, `DenseMap`, and unordered sets/maps.

## Integration Points

`RewriteInstance` selects and installs a `ProfileReaderBase`; BOLT optimization passes later consume the profile annotations attached by this reader. The reader integrates with LTO name normalization helpers, pseudo-probe decoding, call graph matching, and stale-profile handling.

## Risks

Profile matching is heuristic when names or hashes are stale. Incorrect neighbor hashes, LTO common-name grouping, or pseudo-probe majority matching can attribute profile data to the wrong function. `matchProfileToFunction()` asserts uniqueness, so callers must avoid assigning multiple profiles to the same binary function. The reader is not a trusted source, so consumers should not treat it as authoritative debug or binary metadata.

## Test and Build Signals

Build signals include successful compilation against profile and pseudo-probe APIs. Behavioral signals include YAML detection, exact-name matching, LTO/common-name matching, hash and call-graph matching, pseudo-probe partial matching, stale-profile inference, duplicate-match rejection, and correct `mayHaveProfileData()` behavior for both profiled and unprofiled functions.
