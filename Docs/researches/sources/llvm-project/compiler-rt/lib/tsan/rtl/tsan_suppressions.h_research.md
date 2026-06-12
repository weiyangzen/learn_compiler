# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_suppressions.h

## Purpose
This header declares TSan suppression category names and suppression query functions.

## Important APIs/data structures
It defines constants such as `kSuppressionRace`, `kSuppressionRaceTop`, `kSuppressionMutex`, `kSuppressionThread`, `kSuppressionSignal`, `kSuppressionLib`, and `kSuppressionDeadlock`. It declares `InitializeSuppressions`, `Suppressions`, `PrintMatchedSuppressions`, and overloads of `IsSuppressed`.

## Control flow
Consumers initialize suppressions once, then query by report type plus either a report stack or report location. The implementation returns the matched PC/address and optionally the matched `Suppression`.

## Dependencies
It depends on sanitizer `SuppressionContext` declarations and `tsan_report.h` report types.

## Integration points
Included by report generation and runtime initialization code. Suppression constants must match user-visible suppression syntax accepted by sanitizer common.

## Risks
Category strings are part of the external suppression contract. Adding or renaming report categories without coordinating this header and implementation breaks user suppression files.

## Test/build signals
Compilation validates declarations against implementation. Report tests with suppression files validate user-visible behavior.
