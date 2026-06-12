# Research: sources/llvm-project/lld/test/MachO/tapi-link-by-arch.s

## Purpose
Verifies that lld selects the correct TAPI slice for arm64 iOS, x86_64 simulator, and arm64 simulator and diagnoses unavailable symbols. The file is a lit-style regression test for TAPI symbol availability by architecture/platform.

## Important APIs/Data Structures
TAPI stub architecture/platform records, `-arch`, `-platform_version`, symbol availability, and undefined-symbol diagnostics. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The same source is assembled for three triples; two incompatible target/platform combinations are expected to fail for `_arm64_sim_only`, while arm64 simulator succeeds.
The RUN pipeline has 10 command lines; it starts with `mkdir -p %t` and finishes with `/dev/null %S/Inputs/libStubLink.tbd %t/arm64-sim.o`.

## Dependencies
Requires x86 and aarch64 and uses `llvm-mc`, `%no-arg-lld`, local `Inputs/libStubLink.tbd`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86, aarch64; tools: `llvm-mc`, `%no-arg-lld`, `FileCheck`.

## Integration Points
Covers TAPI architecture/platform filtering during symbol resolution.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Wrong slice selection can accept unavailable APIs or reject valid simulator symbols.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Expected undefined-symbol diagnostics for incompatible slices and successful arm64-simulator link are the signals.
Additional signals: sample expected output: `REQUIRES: x86, aarch64`; `RUN: mkdir -p %t`; `RUN: llvm-mc -filetype obj -triple arm64-apple-ios14.4 %s -o %t/arm64-ios.o`.
