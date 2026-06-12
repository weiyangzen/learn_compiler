# Research: sources/linux/tools/testing/ktest/compare-ktest-sample.pl

## Purpose

`compare-ktest-sample.pl` compares option names used by `ktest.pl` with option names documented in `sample.conf`. It helps keep the sample configuration synchronized with the script.

## Important APIs/Data Structures

`%opt` stores option names discovered in `ktest.pl` from hash accesses, hash initializer entries, and `set_test_option()` calls. `%samp` stores option names found in `sample.conf` assignment lines, including commented examples. Output lines prefixed `opt =` indicate options missing from the sample; `samp =` indicates sample entries not found in code.

## Control Flow

The script opens `ktest.pl`, scans each line with regular expressions to populate `%opt`, then opens `sample.conf` and populates `%samp`. It prints keys present in one set but absent from the other.

## Dependencies

It depends on Perl and on being run from the ktest directory where `ktest.pl` and `sample.conf` are present. It uses simple regex parsing rather than a Perl parser.

## Integration Points

It is a maintenance helper for ktest documentation and examples. Developers can run it after adding/removing ktest options.

## Risks

Regex extraction can miss dynamic option names or capture false positives. It has no strict mode and no explicit open-error handling. It compares names only, not semantics or descriptions.

## Test/Build Signals

No output means the discovered option sets match. `opt = ...` and `samp = ...` lines identify synchronization gaps to investigate.
