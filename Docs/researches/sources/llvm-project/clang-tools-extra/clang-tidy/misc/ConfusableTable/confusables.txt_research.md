# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/confusables.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b696b4d25668_0001: lines 1-3376
- chunk_42270ec2ab88_0002: lines 3377-6371
- chunk_dee27bd83c21_0003: lines 6372-9685

## Synthesized Findings

### chunk_b696b4d25668_0001 lines 1-3376

# Chunk Research: chunk_b696b4d25668_0001

Source path: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/confusables.txt`
Line range: 1-3376

## Scope

This chunk is the opening range of Unicode `confusables.txt` as vendored for clang-tidy's `misc-confusable-identifiers` support. It starts with Unicode metadata and license comments, then contains 2,432 mapping records from UTS #39 Version 16.0.0 dated 2024-08-14.

The content is data, not executable C++ code. Each non-comment mapping line follows the Unicode confusables table shape:

`<source code point> ; <target code point sequence> ; MA ; # display/comment metadata`

All records visible in this chunk use type `MA`. Many comments also include `#*` and trailing `->...` chains from the upstream data; the local generator ignores those comment fields.

## APIs and Data Contract

- Source data API: one source Unicode scalar value in hexadecimal maps to one or more target Unicode scalar values in hexadecimal. Examples visible in this chunk include combining marks to canonical-looking combining marks, whitespace to `0020`, punctuation to ASCII punctuation, digits to ASCII-like digits, and cross-script letters to Latin skeleton letters.
- Consumer-facing generated API: CMake runs `clang-tidy-confusable-chars-gen` over this file to produce `Confusables.inc`, which declares `ConfusableEntries[]` as sorted `{ llvm::UTF32 codepoint; llvm::UTF32 values[N]; }` records.
- Target sequences in this chunk range from one code point to six code points. The maximum visible sequence is at line 2755, mapping to `006C 0335 006C 0335 0053 0335`.
- Dense target families visible in this chunk include mappings to `0028` left parenthesis, `006C` Latin small `l`, `00B7` middle dot, `006F` Latin small `o`, `004F` Latin capital `O`, `0027` apostrophe, `0069` Latin small `i`, and Latin letters `A` through `R`.
- The chunk includes confusables for combining marks and scripts early in the file, then broad punctuation/symbol groups, then number and Latin-letter skeleton groups. The final line in this chunk is inside the `m -> rn` confusable family.

## Control Flow

There is no control flow in this file. Effective control flow is in consumers:

- The generator reads the file, skips lines starting with `#`, splits remaining lines on `;`, parses the first field as a UTF-32 source code point, parses the second field as a UTF-32 target sequence, appends a zero sentinel to each target sequence, sorts entries by source code point, and emits `Confusables.inc`.
- `ConfusableIdentifierCheck.cpp` later builds an identifier skeleton by decoding each UTF-8 code point, binary-searching `ConfusableEntries`, and replacing matching code points with their generated target sequence.
- Blank lines in this chunk are separators for readability. LLVM `SplitString` omits empty fragments, so they do not become records in the generator's line loop.

## State and Data Model

The chunk models a static Unicode skeleton mapping table:

- Source state is a single Unicode code point from the original identifier text.
- Target state is a replacement sequence of one or more Unicode code points used to form a visual skeleton.
- The `MA` status is preserved in the raw file but not represented in the generated C++ table.
- Comment-side human-readable glyphs, Unicode character names, `#*` markers, and trailing mapping chains are documentation only for the local build path.
- Generated state is process-static data in `Confusables.inc`; runtime checking does not mutate it.

Important visible groups:

- Lines 1-11: file identity, Unicode copyright/terms, UTS #39 version, and documentation URL.
- Lines 12-220: combining mark, Hebrew, Arabic, Indic, Syriac, NKO, and related accent/diacritic confusables.
- Lines 221-644: whitespace, hyphen/minus, punctuation, middle-dot, Canadian syllabics, danda, quotation mark, apostrophe, and bracket-like skeletons.
- Lines 645-1399: parenthesized/enclosed characters, bracket pairs, slashes, math operators, APL/symbols, box drawing, arrows, musical symbols, prolonged sound mark, and currency/special symbols.
- Lines 1400-1697: digit and number-like mappings, including mathematical digit styles, segmented/outlined digits, cross-script digit confusables, circled digits, telegraph date/hour symbols, and multi-code-point numeric skeletons.
- Lines 1699-3376: Latin-letter skeleton mappings from mathematical alphabets, fullwidth forms, Greek, Coptic, Cyrillic, Cherokee, Canadian syllabics, Lisu, Warang Citi, Miao, Old Italic, Carian, Deseret, Elbasan, ligatures, and accented/stroked variants through the start of `m -> rn`.

## Dependencies

- Build dependency: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/CMakeLists.txt` invokes `clang-tidy-confusable-chars-gen` with this file and emits `Confusables.inc`.
- Generator dependency: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/BuildConfusableTable.cpp` depends on this exact semicolon-delimited format and on hexadecimal code point fields.
- Runtime dependency: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableIdentifierCheck.cpp` includes the generated `Confusables.inc` and assumes the generated entries are sorted for `lower_bound`.
- Unicode dependency: semantics come from Unicode Security Mechanisms UTS #39 and the upstream `confusables.txt` data version named in the header.

## Risks

- The generator does not check `argc` before reading `argv[1]` and `argv[2]`, and it does not check `getAsInteger` parse results for code point fields. Malformed invocation or malformed table rows can therefore fail poorly or silently emit bad code point data.
- The check deliberately skips TR39's NFD preprocessing and final NFD reapplication. Mappings in this chunk involving combining marks and precomposed-looking forms can therefore cause false positives or missed equivalences compared with full TR39 skeleton behavior.
- Multi-code-point targets can expand identifiers substantially. Consumers assume a fixed stack buffer of 32 UTF-8 bytes per mapped code point, so any future Unicode update with longer target sequences could stress that assumption.
- The table is data-sensitive. Editing code points, target sequences, or even line formatting can change diagnostics from `misc-confusable-identifiers`.
- Some visible mappings intentionally normalize ASCII characters themselves, such as `0031 -> 006C` and `006D -> 0072 006E`. These can surprise callers expecting only non-ASCII inputs to map.
- The chunk boundary cuts through a semantic family: `m`/mathematical-small-m mappings to `rn` continue after line 3376.

## Unresolved Cross-Chunk References

- Lines after 3376 continue the `m -> rn` family and then later Latin-letter skeleton families from `s` onward; this chunk alone does not cover the complete alphabetic confusable table.
- The complete generated `Confusables.inc` shape depends on the largest target sequence across the whole file, not only this chunk.
- Full validation of warnings requires later chunks plus `ConfusableIdentifierCheck.cpp` behavior, especially context filtering and diagnostics after skeleton construction.
- Upstream Unicode update policy is outside this chunk; this range only records the vendored UTS #39 16.0.0 data visible here.


### chunk_42270ec2ab88_0002 lines 3377-6371

# Chunk Research: chunk_42270ec2ab88_0002

Source path: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/confusables.txt`  
Line range: 3377-6371

## Scope

This chunk is a Unicode TR39 `confusables.txt` data slice used by clang-tidy's `misc-confusable-identifiers` check. It contains table rows only, not executable C++ code. Each data row maps one source Unicode code point to a skeleton/prototype sequence:

`<source hex> ; <target hex sequence> ; MA # human-readable comment`

Within this range there are 2,995 physical lines: 2,106 data rows and 889 blank separator lines. There are no standalone comment/header lines in the chunk. The range starts in the middle of the Latin `m`/`rn` equivalence group and ends in the middle of early Hangul decomposition rows.

The chunk covers mappings for Latin/math styled letters and symbols, Cyrillic, Armenian, Hebrew, Arabic presentation forms and ligatures, Indic scripts, Southeast Asian scripts, Runic/Old Hungarian, and the beginning of Hangul compatibility/jamo mappings. Many rows normalize visually related styled letters to ASCII letters, but many others normalize to non-ASCII skeletons or multi-codepoint sequences.

## APIs And Data Contract

The "API" exported by this text is the row format consumed by `clang-tidy-confusable-chars-gen` in `ConfusableTable/BuildConfusableTable.cpp`:

- The first semicolon-separated field is a hexadecimal UTF-32 source code point.
- The second field is one or more hexadecimal UTF-32 target code points.
- The third field is the table type, consistently `MA` in this chunk.
- The trailing `#` comments are descriptive metadata and alternate skeleton breadcrumbs; the current generator ignores them after splitting fields.

Important table surfaces visible in this chunk:

- Lines 3377-3393 finish part of the `m` to `rn` skeleton group, including mathematical styled small `m`, Ahom KA, mill sign, and stroked/hooked/tilde variants.
- Lines 3397 onward cover `s`, `S`, `t`, `T`, `u`, `U`, `v`, `V`, `w`, `W`, `x`, `X`, `y`, `Y`, `z`, and `Z` skeleton groups, with many mathematical alphanumeric, fullwidth, Cherokee, Warang Citi, Deseret, Lisu, Cyrillic, Greek, and symbol sources.
- Lines around 4000-4304 include dense Cyrillic-to-Cyrillic or Cyrillic-to-Latin-looking mappings, including decompositions using combining marks such as comma below and overlays.
- Lines around 4305-4397 transition through Armenian and Hebrew letters and ligatures, including Armenian ligature expansions and Hebrew presentation forms.
- Lines around 4405-5300 are heavily Arabic, including Arabic presentation forms, mathematical Arabic letters, and multi-letter ligatures. Two rows include explicit spaces in the target skeleton: `FDFB` at line 4558 and `FDFA` at line 4870.
- Lines around 5300-5899 include Devanagari, Bengali, Tirhuta, Gurmukhi, Gujarati, Tamil, Telugu, Kannada, Malayalam, Sinhala, Thai, Lao, Tibetan, Myanmar, Khmer, and related Indic/Southeast Asian sign and letter confusables.
- Lines 5900-6364 include Runic, Old Hungarian, symbols, and supplementary-plane letters/symbols that map to Runic or related skeletons.
- Lines 6366-6371 begin Hangul compatibility and jamo mappings, ending with `11A9`, `3132`, and `1101` mapping to doubled choseong kiyeok.

The generator sorts all parsed entries by source code point before emitting `Confusables.inc`, so the physical order in this source file is for Unicode table organization, not lookup order in the compiled check.

## Control Flow

There is no runtime control flow in this chunk. Its effective build/runtime flow is:

1. `sources/llvm-project/clang-tools-extra/clang-tidy/misc/CMakeLists.txt` invokes `clang-tidy-confusable-chars-gen` with this `confusables.txt`.
2. `BuildConfusableTable.cpp` reads the whole file, skips lines starting with `#`, splits non-comment lines on semicolons, parses UTF-32 code points, appends a zero sentinel to each target sequence, sorts entries, and writes `Confusables.inc`.
3. `ConfusableIdentifierCheck.cpp` includes `Confusables.inc` as a sorted array of `{ codepoint, values[N] }`.
4. `skeleton(StringRef Name)` decodes each UTF-8 identifier code point, binary-searches the generated table, and appends either the mapped skeleton sequence or the original UTF-8 bytes.
5. End-of-translation-unit analysis groups declarations by skeleton and diagnoses distinct identifiers that collide in relevant declaration contexts.

This chunk affects the binary-search table contents and also the fixed target-array width. The longest target sequence observed here is the Arabic `FDFA` ligature at line 4870 with 18 target code points before the generator's sentinel.

## State And Invariants

- This chunk defines no mutable program state. It contributes static data to the generated `ConfusableEntries[]` table.
- Every nonblank row in this line range must remain parseable as at least two semicolon-separated fields. Blank lines are accepted by the current generator only if the split behavior yields enough fields; this file's existing format is therefore part of the practical contract.
- The first field must fit in UTF-32 and must be unique after whole-file sorting for deterministic lookup behavior. Duplicate source code points would produce ambiguous lower-bound lookup semantics.
- The second field may contain a single code point or a sequence. In this chunk, 913 rows have multi-codepoint targets, 890 distinct target sequences appear, and 128 rows are marked in comments with `#*`.
- Target sequences are not restricted to ASCII. They include combining marks, Arabic and Indic marks, Hebrew/Armenian letters, Runic letters, Hangul jamo, spaces, and supplementary-plane relationships.
- Combining-mark targets are common. Examples include overlays for stroked Latin-like letters, Arabic small high marks such as `06DB`, Indic viramas, and script-specific vowel signs.
- Comments after the second `#` often show transitive or alternate skeleton hints such as `# ->m->`, `# ->շ->`, or Arabic presentation-form equivalents. The current generator does not consume these hints; only the explicit target field controls compiled behavior.

## Dependencies

- `BuildConfusableTable.cpp` supplies the parser and code generator for this source data.
- `misc/CMakeLists.txt` wires `ConfusableTable/confusables.txt` into the `Confusables.inc` custom command and makes `clangTidyMiscModule` depend on `genconfusable`.
- `ConfusableIdentifierCheck.cpp` consumes the generated table in the local `skeleton()` function used by `misc-confusable-identifiers`.
- LLVM support dependencies include `MemoryBuffer`, `StringRef` splitting/trimming, UTF conversion helpers, sorting, and `SmallVector`.
- The source data is derived from Unicode Security Mechanisms for UTS #39, version 16.0.0, with the file header outside this chunk showing date `2024-08-14`.
- Correct semantics depend on the rest of `confusables.txt`; skeleton collision behavior is whole-file, not chunk-local.

## Risks

- Chunk boundaries split semantic groups. The preceding lines 3371-3376 contain earlier `m` to `rn` rows, and following lines 6373 onward continue Hangul decompositions. A merged report must not treat this chunk as a self-contained table section.
- The current clang-tidy skeleton implementation intentionally skips TR39 NFD normalization steps. Rows in this chunk that use combining marks or decomposed targets can therefore produce false positives or missed equivalences relative to the full TR39 skeleton algorithm.
- The generated UTF-8 conversion buffer in `skeleton()` is fixed at 32 bytes. The 18-codepoint `FDFA` target at line 4870 is a visible stress case because its UTF-8 expansion can exceed small assumptions if similar long mappings grow in future Unicode data.
- Rows with spaces in targets (`FDFB`, `FDFA`) mean skeletons are not always identifier-like strings. This is acceptable for collision keys but can surprise tools that assume skeletons only contain letters or marks.
- Bidirectional and right-to-left scripts dominate the Arabic/Hebrew portion. The source text includes visually confusing directionality in comments, although no explicit `200E`, `200F`, or `061C` target code points were observed in this chunk.
- Any manual edit to hexadecimal fields changes clang-tidy diagnostics globally. A single wrong mapping can introduce false alarms or hide real confusable identifiers across C/C++ projects.
- The generator ignores parse errors from `getAsInteger`; malformed hex could silently become zero-valued entries unless surrounding LLVM behavior changes or caller checks are added.
- The table is sorted after parsing, so source order mistakes may not be visible in generated output; validation should check duplicate source keys, malformed rows, and generated array width.

## Unresolved Cross-Chunk References

- Lines before 3377 are required to complete the `m`/`rn` group and to understand whether all Latin/math styled `m` variants are covered.
- Lines after 6371 are required to complete the Hangul compatibility and jamo decomposition groups that start at the end of this chunk.
- Whole-file analysis is needed to detect duplicate source code points, target sequences introduced earlier/later, and the actual maximum target width used for `Confusables.inc`.
- Consumer behavior also depends on identifiers that appear in C/C++ ASTs, declaration-context filtering, and skipped Unicode normalization in `ConfusableIdentifierCheck.cpp`, none of which are visible in the data file chunk itself.
- Unicode update policy and provenance are established by the file header and external Unicode TR39 data, outside this line range.


### chunk_dee27bd83c21_0003 lines 6372-9685

# Chunk Research: chunk_dee27bd83c21_0003

Source path: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/confusables.txt`  
Line range: 6372-9685

## Scope

This chunk is the final chunk of Unicode TR39 `confusables.txt` as vendored for clang-tidy's `misc-confusable-identifiers` check. It starts at a blank separator before Hangul mappings, continues through the end of the data table, and ends with the file-level count marker `# total: 6355`.

The range contains data records only. There are no C/C++ functions, classes, macros, includes, build rules, or executable branches in this file chunk. Each non-comment record has the Unicode confusable mapping form:

`<source code point> ; <skeleton code point sequence> ; MA # comments`

All parsed records visible here use the `MA` type. The comments preserve rendered characters, Unicode names, and sometimes an additional skeleton trace after a second `#`. Lines with `#*` comments mark mappings that Unicode annotates specially in the source data, but the local generator treats them the same as other records.

## APIs And Exports

This text file exports no symbols by itself. Its effective API is the table input consumed by `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/BuildConfusableTable.cpp`, which emits `Confusables.inc` for `ConfusableIdentifierCheck.cpp`.

Data exported by this chunk includes:

- Hangul jamo and compatibility-jamo mappings from line 6373 through the early 7000s. These normalize conjoining jamo, jongseong/final consonants, compatibility Hangul letters, extended Hangul-A/B forms, and vowel composites into one or more skeleton code points.
- Hangul mappings that deliberately use CJK ideograph `4E28` and Katakana-Hiragana prolonged sound mark `30FC` as skeleton pieces for visually similar vertical strokes and long-vowel marks. Examples include Hangul vowel composites such as `1162`, `1164`, `1166`, `1168`, `116B`, `1170`, and later `119*`/`D7B*` entries.
- Script-specific tail mappings before the main CJK block: one Katakana-to-Hiragana mapping for `30D8 -> 3078`, APL/symbol-to-Masu-mark mappings, Yi radical-to-syllable mappings, Lisu/Miao/Deseret visual mappings, Pau Cin Hau tone decompositions, Carian/symbol mappings, Osmanya/Old Persian/Ugaritic/Cuneiform/Meroitic/Egyptian/Hangzhou examples.
- A large CJK section mapping CJK compatibility ideographs, Kangxi radicals, CJK radicals/strokes, simplified radical forms, and selected unified ideograph variants to canonical CJK unified ideograph skeletons.
- End-of-file total marker `# total: 6355`, which documents the full upstream table's record count, not just this chunk's count.

Approximate chunk composition from local inspection: 1817 non-comment records in this range, 327 records with `#*` comments, about 401 lines mentioning Hangul, about 1413 lines mentioning CJK, about 211 mentioning Kangxi radicals, and about 1002 mentioning CJK compatibility ideographs.

## Control Flow

There is no runtime control flow in this chunk. The relevant processing flow is external:

1. `BuildConfusableTable.cpp` reads this file from the path passed by the build system.
2. It splits input into lines, skips lines beginning with `#`, splits remaining lines on semicolons, parses the left-hand source code point and right-hand skeleton code point sequence as hexadecimal UTF-32 values, appends a zero sentinel to each skeleton sequence, sorts all entries, and writes a C++ initializer array named `ConfusableEntries`.
3. `ConfusableIdentifierCheck.cpp` includes generated `Confusables.inc`; its `skeleton(StringRef Name)` function decodes each UTF-8 identifier code point, binary-searches `ConfusableEntries`, and replaces mapped code points with the generated skeleton sequence.

Within this data chunk, ordering is mainly upstream/generated-file structure rather than lookup order, because the generator sorts entries after parsing. The order still matters for reproducible review and for detecting accidental upstream table drift. Blank lines are used as visual separators and are ignored by the parser only if they are part of the split input behavior; non-comment malformed nonblank lines would be parser failures.

## State And Data Model

The state represented here is the latter part of the Unicode confusable skeleton mapping table used to compare C/C++ identifiers for visual similarity.

Each data row models:

- A source Unicode scalar value in uppercase hexadecimal.
- One or more destination skeleton scalar values, also uppercase hexadecimal and space-separated.
- A mapping status field, `MA`, which is parsed only as an unused third semicolon-separated field by the local generator.
- Human-readable comments with rendered source/destination glyphs, Unicode names, and optional skeleton derivation traces.

Important data families in this range:

- Hangul choseong/jongseong compatibility: Many compatibility Hangul letters and final consonants map to normalized leading-consonant jamo sequences. For example, final or compatibility forms of composite consonants map to `1100`, `1102`, `1103`, `1105`, `1106`, `1107`, `1109`, `110B`, and related decomposed sequences.
- Hangul vowel composites: Jungseong and compatibility vowel forms map to normalized jamo or mixed skeletons. Some vowel skeletons use CJK vertical stroke `4E28` instead of Hangul `1175` for visual equivalence with a bare vertical line, which ties this Hangul block into later CJK radical/stroke mappings.
- CJK radical/stroke families: Kangxi radicals `2F00`-style entries, CJK radicals `2E80`-style entries, and CJK strokes `31D*` map to corresponding CJK unified ideographs such as `4E28`, `4E59`, `5200`, `529B`, `53E3`, and many others.
- CJK compatibility ideographs: Most of the chunk after the Hangul section maps `F900`/`FAxx`/`2F8xx`-style compatibility ideographs to unified ideographs, including high-plane compatibility forms and CJK Extension code points.
- Variant unified ideographs: Some mappings are between ordinary CJK unified ideographs, not only compatibility blocks, where Unicode's confusable skeleton chooses one form as the representative. Examples in this chunk include mappings such as `5002 -> 4F75`, `503C -> 5024`, `555F -> 5553`, `58EB -> 571F`, and similar variant pairs throughout the CJK section.
- Multiple sources per skeleton: Many skeletons have several source rows mapping to the same target, such as radicals plus compatibility ideographs mapping to one CJK unified ideograph, or multiple compatibility forms mapping to one target.

The chunk's final `# total: 6355` is comment data for upstream table accounting. It is not consumed as a mapping by the generator because comment lines are skipped.

## Dependencies

Local dependencies visible from repository references:

- `sources/llvm-project/clang-tools-extra/clang-tidy/misc/CMakeLists.txt` wires `ConfusableTable/confusables.txt` into generation of `Confusables.inc` with the `clang-tidy-confusable-chars-gen` host tool.
- `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/BuildConfusableTable.cpp` defines the parser and generated array shape. It depends on semicolon-separated fields, hex code points, and destination code point sequences that can be converted later from UTF-32 to UTF-8.
- `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableIdentifierCheck.cpp` includes `Confusables.inc` and relies on sorted entries for `llvm::lower_bound`.
- GN and Bazel overlays also reference this same input to generate or package `Confusables.inc`.
- Upstream Unicode TR39/UTS #39 defines the file format and intended skeleton semantics. The file header outside this chunk says this vendored copy is Unicode Security Mechanisms version 16.0.0 dated 2024-08-14.

This chunk has no local include directives and no direct code-level dependencies within the text file itself.

## Risks And Fragility

- The generator is intentionally simple and parses only the first two semicolon-separated fields. It ignores `MA`, `#*`, Unicode names, and trace comments, so any semantic distinction in those annotations is lost for clang-tidy.
- Because the generator sorts entries after parsing, accidental duplicate source code points across chunks would produce duplicate generated entries. Lookup uses binary search against sorted entries and would observe one duplicate position, but duplicate behavior is not explicitly guarded in this chunk.
- Destination skeleton sequences can be multi-code-point and can include visually chosen representatives from other scripts, especially Hangul-to-CJK `4E28` and Hangul-to-`30FC`. Reviewers must not assume skeletons are canonical Unicode normalization decompositions.
- `ConfusableIdentifierCheck.cpp` notes that clang-tidy skips TR39's NFD normalization steps. For mappings in this chunk that depend on decomposed Hangul or compatibility forms, missing normalization can create false positives or missed equivalences relative to the full TR39 algorithm.
- CJK mappings dominate this chunk and include compatibility ideographs, radicals, strokes, simplified radicals, and selected unified variants. A small table edit can materially change which identifiers are considered confusable, especially for projects using CJK identifiers.
- The data contains non-ASCII rendered glyph comments. Tooling that rewrites encodings, strips comments, or mishandles bidirectional/zero-width formatting could make manual review difficult even if parsed code points remain intact.
- The EOF `# total: 6355` can become stale if records are added or removed. The generator does not validate it, so stale totals are a human/release-process risk rather than a build failure.
- Blank lines are common. The current generator splits and parses every non-`#` line; if an actually empty line is passed through as a line with fewer than two semicolon fields, the tool would report a parse failure. The existing vendored file evidently works in its build context, but line-splitting behavior is part of that assumption.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the overall file. Earlier chunks contain the file header, version/date/license comments, and the preceding confusable records needed to understand full-table coverage and the meaning of `# total: 6355`.
- The first record in this chunk continues the Hangul section from the previous chunk. The previous chunk is needed to identify where the Hangul block begins and whether any leading consonant families were split before `11FA -> 1100 1102`.
- The full set of duplicate-target groups and any duplicate-source validation require all chunks after generator sorting, not just this line range.
- The behavior of generated `Confusables.inc` should be checked in the build output or by running `clang-tidy-confusable-chars-gen`; this chunk report did not generate or inspect the produced include file.
- Whether these Unicode 16.0.0 mappings are still current relative to upstream `latest/confusables.txt` is outside this chunk. The merged report should decide whether freshness matters for the repository snapshot.

