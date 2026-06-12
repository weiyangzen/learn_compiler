# Research: sources/llvm-project/libcxx/test/std/input.output/iostreams.requirements/lit.local.cfg

## Purpose
This lit configuration marks the surrounding iostream-related test directory unsupported when libc++ is built without localization support. It is infrastructure rather than a C++ conformance test, but it directly controls whether non-trivial iostream tests in the subtree run.

## Important APIs/Data Structures
- `config.available_features` is queried for `no-localization`.
- `config.unsupported` is assigned to disable the directory for that feature set.

## Control Flow
- At lit discovery time the file checks the feature set once.
- If `no-localization` is present, all tests covered by this local config are skipped as unsupported.

## Dependencies
- Depends on LLVM lit configuration objects exposed as `config`.
- No C++ headers or runtime library components are involved.

## Integration Points
- Integrates with libc++ test discovery and feature-based test selection.
- Protects iostream tests that rely on locale facets and localized stream behavior.

## Risks
- If this gate is too broad, valid locale-independent tests may be skipped in no-localization builds.
- If it is removed or narrowed incorrectly, tests can fail for configurations where iostream localization is intentionally unavailable.

## Test/Build Signals
- Build signal is lit test selection: affected tests become unsupported, not failed.
- The file has no standalone compile or run phase.
