# Research: sources/linux/fs/unicode/mkutf8data.c

## Purpose
This host program generates the compact Unicode normalization/casefolding trie data emitted as `utf8data.c`. It parses Unicode Character Database files, expands decompositions, validates normalization behavior, reduces trie storage, and writes C tables used by the runtime normalizer.

## Important APIs/Data Structures
Global input/output file names default to the standard UCD text files and `utf8data.c`, with command-line overrides. `struct unicode_data` stores per-codepoint generation, canonical combining class, correction age, UTF-32 decompositions, and UTF-8 decompositions. `struct tree` represents one normalization trie version/type and holds callbacks for leaf comparison, size, indexing, marking, and emission. `struct node` represents compact trie nodes. The emitted data consists of `utf8agetab`, `utf8nfdicfdata`, `utf8nfdidata`, and a packed `utf8data` byte array.

## Control Flow
`main()` initializes all codepoint records, parses age and combining-class files, reads canonical decomposition and casefold data, applies default-ignorable mappings, loads normalization corrections, synthesizes Hangul decompositions, recursively expands NFDI and NFDICF mappings, converts UTF-32 decompositions to UTF-8, creates versioned trie sets, populates them with valid codepoints and corrections, prunes and indexes nodes, emits compact trie bytes, verifies the trees, runs normalization tests, and writes the generated C file.

The generator has a runtime copy of lookup/cursor logic similar to `utf8-norm.c`, allowing it to validate generated data before writing. `normalization_test()` reads `NormalizationTest.txt`, converts source and expected forms to UTF-8, normalizes through the generated trie, and treats failures as fatal.

## Dependencies
The program uses standard C library file I/O, allocation, assertions, string parsing, `getopt()`, and errno reporting. Its input contract is the set of Unicode text files passed by the Makefile regeneration rule. Its output contract is the `struct utf8data_table` layout declared in `utf8n.h`.

## Integration Points
The Makefile builds this as a host tool and runs it only when `REGENERATE_UTF8DATA=1`. Runtime files depend on the shape of the generated arrays and leaf/trie encoding constants matching `utf8-norm.c`. The generated `utf8_data_table` is later requested by `utf8_load()` in `utf8-core.c`.

## Risks
This file duplicates trie interpretation and normalization cursor behavior from the runtime path; divergence between generator and runtime logic can create data that verifies in the generator but behaves differently in-kernel. Fixed-size temporary mappings rely on Unicode decomposition bounds noted by comments. Regeneration is sensitive to UCD file format changes, version-age ordering, correction handling, default-ignorable treatment, and Hangul's special non-stored decomposition marker.

## Test/Build Signals
Build signals include successful host compilation of `mkutf8data` and successful Makefile regeneration with all UCD inputs present. Strong test signals are zero failures in `normalization_test()`, successful `trees_verify()`, valid emitted `utf8data.c`, and subsequent kernel compilation of the generated table against `utf8n.h`.
