# Research: sources/llvm-project/libcxx/utils/data/unicode/README.txt

## Purpose

`README.txt` documents the Unicode data bundle checked into `libcxx/utils/data/unicode`. It explains that the directory contains Unicode data files used by libc++ Unicode support, gives the command for refreshing all files from the latest published Unicode Character Database, and maps each data file to the libc++ generator script that consumes it.

This is operational documentation rather than executable code. Its purpose is to keep Unicode data updates reproducible and to make ownership of generated libc++ Unicode artifacts visible.

## Important APIs/Data Structures

The main structure is a manifest of source data files:

- `GraphemeBreakProperty.txt` from the UCD auxiliary directory, used by `libcxx/utils/generate_extended_grapheme_cluster_table.py`.
- `emoji-data.txt` from the UCD emoji directory, also used by `libcxx/utils/generate_extended_grapheme_cluster_table.py`.
- `GraphemeBreakTest.txt` from the UCD auxiliary directory, used by `libcxx/utils/generate_extended_grapheme_cluster_test.py`.
- `DerivedCoreProperties.txt` and `DerivedGeneralCategory.txt`, used by `libcxx/utils/generate_escaped_output_table.py`.
- `EastAsianWidth.txt`, used by `libcxx/utils/generate_width_estimation_table.py`.

The README also defines an update command using `wget` with six Unicode `latest` URLs. The command is effectively the API for refreshing local data inputs.

## Control Flow

The intended workflow is sequential:

1. Run the documented `wget` command from the directory containing the README.
2. Replace the local Unicode data files with the latest upstream UCD versions.
3. Build the `libcxx-generate-files` target.
4. Let the generator scripts update generated Unicode files and tests.

The file does not describe conditional branches or partial update modes. It presents Unicode data updates as an all-files refresh followed by regeneration.

## Dependencies

The README depends on Unicode's public UCD URL layout, including `Public/UCD/latest/ucd`, `auxiliary`, `emoji`, and `extracted` paths. It also depends on the presence of libc++ generator scripts under `libcxx/utils`.

The workflow assumes `wget` is available and that the build environment has a `libcxx-generate-files` target. Since the URLs use `latest`, the exact upstream version can change over time; reproducibility depends on recording the resulting file headers or pinning versions elsewhere when needed.

## Integration Points

This document ties source data to generated libc++ artifacts. The most direct integration points are:

- Extended grapheme cluster table generation from grapheme break properties and emoji data.
- Extended grapheme cluster conformance test generation from `GraphemeBreakTest.txt`.
- Escaped-output table generation from derived core properties and general categories.
- Width-estimation table generation from East Asian width data.

It also integrates with the build system through the `libcxx-generate-files` target, which is the documented regeneration gate after data refresh.

## Risks

The `latest` URLs make the update process convenient but not fully pinned. Running the command at different dates can fetch different Unicode versions, so downstream generated files may change substantially.

Partial updates are risky. The files describe related Unicode properties and tests; updating only one can desynchronize generated tables from generated tests.

The `EastAsianWidth.txt` entry includes its source URL but lacks the explicit `Source:` label used by the other entries. That is harmless for a human reader but could matter if future tooling tries to parse this README as a strict manifest.

The README does not mention post-generation test commands, review expectations, or how to handle local modifications. Maintainers must infer those from libc++ development practice.

## Test/Build Signals

The key build signal is a successful `libcxx-generate-files` target after refreshing data. Additional signals are clean diffs in generated Unicode tables/tests and successful libc++ test runs covering escaped output, width estimation, and extended grapheme cluster behavior.

For this README itself, useful checks are that every listed file exists in `libcxx/utils/data/unicode`, every listed generator path exists under `libcxx/utils`, and the refresh URLs still resolve to Unicode public data files.
