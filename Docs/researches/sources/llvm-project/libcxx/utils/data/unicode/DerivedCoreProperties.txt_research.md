# Research: sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_eca093ed1522_0001: lines 1-3282
- chunk_03b67a66b425_0002: lines 3283-6186
- chunk_f45f4e15b1a9_0003: lines 6187-9378
- chunk_00ba4b68a0da_0004: lines 9379-12530
- chunk_8881dec74f5a_0005: lines 12531-13362

## Synthesized Findings

### chunk_eca093ed1522_0001 lines 1-3282

# Chunk Research: chunk_eca093ed1522_0001

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`  
Line range: 1-3282

## Scope

This chunk is the opening segment of the Unicode Character Database file `DerivedCoreProperties-16.0.0.txt`, dated 2024-05-31. It contains the file header, license/documentation comments, five complete derived-property sections, and the beginning of a sixth:

- `Math`, lines 12-257, complete, 241 ranges, 2312 total code points.
- `Alphabetic`, lines 261-1444, complete, 1179 ranges, 142759 total code points.
- `Lowercase`, lines 1448-2142, complete, 690 ranges, 2569 total code points.
- `Uppercase`, lines 2146-2806, complete, 656 ranges, 1978 total code points.
- `Cased`, lines 2810-2991, complete, 176 ranges, 4578 total code points.
- `Case_Ignorable`, lines 2995-3282, partial in this chunk, 282 visible ranges before the chunk ends at `A825..A826`.

The file is data, not executable code. Its behavioral contract is the UCD text format consumed by Unicode data-generation scripts: comment-prefixed metadata and section headers, followed by sorted code point ranges of the form `lower[..upper] ; property # general_category [count] character name`.

## APIs And Data Contract

The effective API exposed by this chunk is a stable plain-text property table:

- Comment lines begin with `#` and include file version, date, Unicode terms URL, UAX #44 documentation URL, section delimiters, property headers, derivation notes, and total-code-point summaries.
- Data records begin with uppercase hexadecimal scalar values. Ranges use `..`; singleton records omit the upper bound.
- The field before `#` is the binary derived property name, such as `Math`, `Alphabetic`, `Lowercase`, `Uppercase`, `Cased`, or `Case_Ignorable`.
- The first token after `#` is the General_Category abbreviation or aggregate category visible for the range, for example `L&`, `Lo`, `Lm`, `Mn`, `Mc`, `Sm`, `So`, `Cf`, `Sk`, `Po`, `Pi`, `Pf`, `Me`, `Nd`, `Nl`, `Ps`, and `Pe`.
- Bracketed counts are explanatory and redundant with the explicit code point ranges. Robust parsers should compute ranges from the hexadecimal bounds, not from the comment count.

The complete sections are derived from Unicode-level definitions recorded in the section comments:

- `Math` is generated from `Sm + Other_Math`.
- `Alphabetic` is generated from `Uppercase + Lowercase + Lt + Lm + Lo + Nl + Other_Alphabetic`.
- `Lowercase` is generated from `Ll + Other_Lowercase`.
- `Uppercase` is generated from `Lu + Other_Uppercase`.
- `Cased` follows Unicode Standard Definition D135: `Lowercase`, `Uppercase`, or General_Category `Titlecase_Letter`.
- `Case_Ignorable` follows Unicode Standard Definition D136: selected word-break classes plus `Mn`, `Me`, `Cf`, `Lm`, or `Sk`.

## Control Flow

There is no runtime control flow inside this file. The relevant processing flow is imposed by consumers:

1. Open `DerivedCoreProperties.txt` as UTF-8.
2. Ignore blank lines and comments except when preserving metadata or section boundaries.
3. Parse range records into lower bound, optional upper bound, property name, and optional diagnostic comment fields.
4. Group or filter by property name.
5. Compact, validate, or emit ranges into generated C++ tables.

Within this chunk, ranges are sorted ascending inside each property section. Consumers that stream through the file can treat `# Derived Property:` headers as state changes, and `# Total code points:` as a validation marker for complete sections. The chunk boundary occurs in the middle of `Case_Ignorable`, so a streaming parser must carry that property state into the next chunk and must not treat line 3282 as a section terminator.

## State

The persistent state represented by this chunk is Unicode 16.0.0 derived-property membership for code points. No mutable program state is present, but downstream generation relies on several implicit invariants:

- Version state: the entire file is tied to Unicode 16.0.0. Mixing this chunk with Unicode data files from another version can produce inconsistent generated tables.
- Section state: each `# Derived Property:` header sets the property for following data lines until the next property header.
- Range state: data lines may be singleton scalars or inclusive ranges, including high-plane values above `FFFF`.
- Validation state: complete sections include `# Total code points:` lines. The partial `Case_Ignorable` section visible here does not include its total in this chunk.

Visible category composition by range count:

- `Math`: mostly `Sm`, mathematical alphabets (`L&`, `Lo`), symbols (`So`), brackets (`Ps`/`Pe`), and a small number of marks, digits, punctuation, and format characters.
- `Alphabetic`: dominated by `Lo`, `Mn`, `Mc`, `L&`, and `Lm`, with smaller `Nl` and `So` coverage.
- `Lowercase`: overwhelmingly `L&`, plus selected `Lm`, `Lo`, `Mn`, `Nl`, and `So` entries.
- `Uppercase`: overwhelmingly `L&`, plus one `Nl` range and three symbol-style uppercase enclosed-letter ranges.
- `Cased`: combines lowercase and uppercase coverage, plus titlecase-derived and compatibility-style ranges.
- `Case_Ignorable`, visible portion: `Mn`, `Lm`, `Sk`, `Cf`, `Me`, and punctuation ranges that match the D136 definition.

## Dependencies

Primary upstream dependencies:

- Unicode Character Database `DerivedCoreProperties.txt`.
- Unicode terms of use and UAX #44 documentation referenced by the file header.
- Other UCD properties from which these derived properties are generated, including General_Category, Other_Math, Other_Alphabetic, Other_Lowercase, Other_Uppercase, Word_Break, and titlecase-letter data.

Local repository dependencies observed by search:

- `sources/llvm-project/libcxx/utils/data/unicode/README.txt` lists `DerivedCoreProperties.txt` as one of the downloaded Unicode inputs.
- `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` opens this file and parses only lines matching `; InCB; ...`. None of lines 1-3282 match that pattern, so this chunk is skipped by that generator.
- `sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_table.py` mentions `DerivedCoreProperties.txt` in comments/docstrings, but the visible implementation opens `GraphemeBreakProperty.txt` and `emoji-data.txt`, not this file.
- Generated headers under `sources/llvm-project/libcxx/include/__format/` cite Unicode data sources, but no direct consumer of `Math`, `Alphabetic`, `Lowercase`, `Uppercase`, `Cased`, or early `Case_Ignorable` was visible in the searched libc++ paths.

## Risks

- Chunk boundary risk: line 3282 cuts off the `Case_Ignorable` section before its total and remaining ranges. Any merged report or parser summary must combine later chunks before validating `Case_Ignorable`.
- Parser specificity risk: consumers expecting only one property family can silently ignore most of this chunk, as the Indic generator does with its `; InCB;` regex. That is safe for that generator but risky if mistaken for full-file validation.
- Unicode-version drift risk: the file header says 16.0.0 while local generator comments use `latest` URLs. Regenerating from a newer upstream URL without updating all peer data files can change code point membership and generated C++ tables.
- Comment-field dependency risk: names, bracketed counts, and category annotations live after `#`. A parser that depends on spacing or names rather than semicolon-separated fields will be brittle.
- High-plane range risk: sections include values above the BMP, such as mathematical alphanumeric symbols, CJK extensions, Egyptian hieroglyphs, and other supplementary-plane scripts. Consumers must store code points in types wide enough for at least `0x10FFFF`.
- Non-obvious membership risk: several properties intentionally include categories that may surprise simple assumptions, such as `Alphabetic` containing marks and number letters, `Uppercase` containing enclosed-letter symbols, and `Math` containing letters and combining marks.

## Unresolved Cross-Chunk References

- The remainder of `Case_Ignorable` starts at line 3283 with `A82C ; Case_Ignorable` and continues in the next chunk. Its total count and full category coverage are unresolved here.
- Later derived properties in the same file are outside this chunk. They may include data directly consumed by libc++ generators, especially `InCB` records for Indic conjunct break generation.
- Full-file integrity checks, including total-code-point validation for `Case_Ignorable` and any later sections, require later chunks.
- Any final per-file report should reconcile this chunk's early property sections with later sections that may overlap code point ranges under different property names.


### chunk_03b67a66b425_0002 lines 3283-6186

# Chunk Research: chunk_03b67a66b425_0002

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`  
Line range: 3283-6186

## Scope

This chunk is a Unicode Character Database data slice from `DerivedCoreProperties-16.0.0.txt`, not source code. It contains semicolon-delimited code point ranges, derived property names, general category annotations, optional range counts, and character-name comments. There are no functions, classes, macros, imports, branches, loops, or executable statements.

The range starts in the middle of the `Case_Ignorable` derived property at `A82C ; Case_Ignorable` and continues through complete case-mapping derived-property sections. It ends at the last visible `Changes_When_Casemapped` data range, `1E900..1E943 ; Changes_When_Casemapped`; the adjacent total line and following `ID_Start` header are outside the requested line range.

Visible property coverage:

- Lines 3283-3508: tail of `Case_Ignorable`, 224 visible ranges and 1,414 visible code points; the section total says 2,749 code points, but earlier ranges are in the previous chunk.
- Lines 3512-4132: complete `Changes_When_Lowercased (CWL)`, 614 ranges, 1,460 code points.
- Lines 4136-4772: complete `Changes_When_Uppercased (CWU)`, 630 ranges, 1,552 code points.
- Lines 4776-5411: complete `Changes_When_Titlecased (CWT)`, 629 ranges, 1,479 code points.
- Lines 5415-6047: complete `Changes_When_Casefolded (CWCF)`, 626 ranges, 1,533 code points.
- Lines 6051-6186: complete list of `Changes_When_Casemapped (CWCM)` ranges, 131 ranges, 2,981 code points; the `# Total code points: 2981` line is immediately after the chunk at line 6188.

## APIs And Data Surface

The data surface is the UCD property table format:

- Each data row maps a single code point or inclusive range to one derived property, for example `A82C ; Case_Ignorable`, `0041..005A ; Changes_When_Lowercased`, or `10400..1044F ; Changes_When_Casemapped`.
- The property after the semicolon is the stable property identifier consumed by parsers. In this chunk those identifiers are `Case_Ignorable`, `Changes_When_Lowercased`, `Changes_When_Uppercased`, `Changes_When_Titlecased`, `Changes_When_Casefolded`, and `Changes_When_Casemapped`.
- The text after `#` is annotation data: general category such as `L&`, `Mn`, `Lm`, `Cf`, `Nl`, or `So`, optional bracketed range size, and human-readable character names. Parsers should treat these comments as explanatory, not as the primary property contract.
- The case-change sections include Unicode definition comments tying the properties to normalized forms and default case algorithms: `toLowercase(toNFD(X))`, `toUppercase(toNFD(X))`, `toTitlecase(toNFD(X))`, `toCasefold(toNFD(X))`, and the `CWCM = CWL or CWT or CWU` relationship.

The chunk is heavily dominated by cased letters in the `Changes_When_*` properties. Special non-`L&` rows include `0345` combining Greek ypogegrammeni (`Mn`), Roman numerals (`Nl`), and circled Latin letters (`So`). The visible `Case_Ignorable` tail is more varied, mostly nonspacing marks (`Mn`) plus modifier letters (`Lm`), format controls (`Cf`), punctuation (`Po`), and modifier symbols (`Sk`).

## Control Flow

There is no runtime control flow in this chunk. The operational flow is data ingestion:

1. A Unicode data consumer reads `DerivedCoreProperties.txt` as UTF-8 text.
2. It skips comment and separator lines, then parses code point ranges and the property field after the semicolon.
3. It expands, compacts, or indexes the ranges into generated lookup tables or runtime property sets.
4. Case algorithms, identifier algorithms, or grapheme/formatting helpers query those generated property sets.

Within this slice, the only implied dependency between visible properties is semantic: `Changes_When_Casemapped` is defined by the file comments as the union of `Changes_When_Lowercased`, `Changes_When_Titlecased`, and `Changes_When_Uppercased`. The file itself does not enforce that relationship procedurally.

## State And Data Effects

- The chunk defines immutable Unicode versioned data. It has no mutable state and performs no I/O by itself.
- Consumers may turn these ranges into generated C++ tables, Python structures, bitsets, interval lists, or test data.
- The visible case-change properties affect decisions such as whether a character is stable under lowercase, uppercase, titlecase, casefold, or any case mapping after NFD normalization.
- The visible `Case_Ignorable` tail affects algorithms that skip marks, format controls, modifier letters, and selected punctuation/symbols while applying context-sensitive casing rules.
- Ordering is part of the expected UCD shape: ranges are sorted within each property section, with section headers and totals separating properties. A consumer that assumes sorted input or section-local accumulation depends on that shape remaining intact.

## Dependencies

- The file header identifies this as Unicode 16.0.0 UCD data dated 2024-05-31 and points to UAX #44 for the data-file format.
- The property semantics depend on the Unicode Standard default case algorithms, especially Section 3.13 definitions D139-D143 as referenced by the section comments.
- `sources/llvm-project/libcxx/utils/data/unicode/README.txt` lists `DerivedCoreProperties.txt` as a vendored Unicode data file fetched from the UCD.
- In this libc++ utility tree, `generate_indic_conjunct_break_table.py` reads `DerivedCoreProperties.txt`, but it targets `InCB` records that occur later in the file, not the properties visible in this chunk.
- `generate_extended_grapheme_cluster_table.py` documents `DerivedCoreProperties.txt` among its Unicode inputs, although the visible implementation in this checkout reads grapheme-break and emoji data directly. This chunk should still be treated as shared vendored Unicode data because update scripts may parse other properties in other revisions.

## Risks And Invariants

- Manual edits are high risk because these rows are normative versioned Unicode data. Changing a range or property name can silently corrupt case behavior in generated tables.
- The chunk starts mid-`Case_Ignorable`; validating the full 2,749-code-point total requires the previous chunk.
- The chunk ends before the `Changes_When_Casemapped` total line. A section parser that requires seeing the total before accepting a property section needs the next line outside this range.
- The `Changes_When_Casemapped` section should equal the union of lower/title/upper change sets. That invariant crosses the complete sections in this chunk, but the file does not encode it mechanically.
- Comments include useful counts and names, but robust parsers should rely on the code point range and semicolon property field. Character names can contain spaces and punctuation and should not be used as delimiters.
- Some ranges have compatibility or normalization-sensitive behavior, such as `0345`, Roman numerals, circled Latin letters, ligatures, Cherokee casing, and supplementary-plane scripts. Simplifying the data to ASCII or BMP-only assumptions would lose required Unicode behavior.
- The visible `Case_Ignorable` rows overlap conceptually with combining-mark and format-control data used by other Unicode algorithms. Consumers must not assume `Case_Ignorable` is equivalent to a single general category.

## Unresolved Cross-Chunk References

- Lines before 3283 contain the `Case_Ignorable` header, definition comments, and earlier ranges from ASCII through earlier scripts.
- Line 6188 contains the `Changes_When_Casemapped` total, and line 6192 begins `ID_Start`; both are adjacent but outside this requested chunk.
- Later `ID_Start`, `ID_Continue`, `XID_Start`, `XID_Continue`, and `InCB` sections are outside the range and are needed to understand identifier and Indic-conjunct consumers of the same file.
- The actual generated C++ tables or runtime uses of these case properties are not visible in this data chunk; downstream generators or consumers determine whether these particular properties are emitted into libc++ artifacts.
- Unicode derivation inputs such as `UnicodeData.txt`, case mapping data, normalization data, and `SpecialCasing.txt` are not present here, so this chunk records the resulting derived properties but not the derivation process.


### chunk_f45f4e15b1a9_0003 lines 6187-9378

# Chunk Research: chunk_f45f4e15b1a9_0003

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`
Line range: 6187-9378

## Scope

This chunk is a Unicode Character Database data slice from `DerivedCoreProperties.txt`. It starts at the end marker for the preceding `Changes_When_Casemapped` section, then contains the complete derived-property tables for `ID_Start`, `ID_Continue`, and `XID_Start`, followed by the opening portion of `XID_Continue` through Tamil letters.

The content is declarative Unicode range data, not executable source. Each non-comment record maps one scalar value or scalar-value range to a derived property and includes comment metadata with general category, range size, and character names. The chunk's visible section boundaries are:

- Lines 6188-6191: `# Total code points: 2981` and separator for the previous `Changes_When_Casemapped` section.
- Lines 6192-6965: full `ID_Start` section, total 141,269 code points.
- Lines 6969-8373: full `ID_Continue` section, total 144,541 code points.
- Lines 8377-9151: full `XID_Start` section, total 141,246 code points.
- Lines 9155-9378: beginning of `XID_Continue`, ending at `0BAE..0BB9 ; XID_Continue`.

## APIs And Data Defined

- The data-file API is the UCD semicolon-delimited range format: `<code point or range> ; <Derived_Property> # <General_Category> [count] <name range>`.
- `ID_Start` defines characters that may start identifiers. Its visible formula is `Lu + Ll + Lt + Lm + Lo + Nl + Other_ID_Start - Pattern_Syntax - Pattern_White_Space`.
- `ID_Continue` defines characters that may continue identifiers. Its visible formula is `ID_Start + Mn + Mc + Nd + Pc + Other_ID_Continue - Pattern_Syntax - Pattern_White_Space`.
- `XID_Start` is `ID_Start` modified for NFKx closure as described by UAX #15, with explicit notes that non-NFKx characters are not removed and that the goal is normalization-stable identifier recognition.
- `XID_Continue` is `Mod_ID_Continue` modified for NFKx closure. Only its beginning appears in this chunk; the full table and total are outside the requested range.

Within lines 6187-9378, there are 3,139 visible property records:

- `ID_Start`: 763 records, from ASCII Latin letters through high CJK unified ideograph ranges up to `31350..323AF`.
- `ID_Continue`: 1,393 records, adding digits, connector punctuation, combining marks, spacing marks, and variation selectors to the identifier-start repertoire.
- `XID_Start`: 766 records, similar to `ID_Start` but adjusted for NFKx closure.
- `XID_Continue`: 217 visible records, from ASCII digits/letters/low line through Tamil `0BAE..0BB9`; the section continues in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. Consumers parse the file sequentially by section:

1. Recognize `# Derived Property:` headers.
2. Read records until the next `# Total code points:` and section separator.
3. Expand scalar ranges such as `0041..005A` or treat them as compact intervals.
4. Generate lookup tables, interval tables, tests, or conformance data for Unicode identifier predicates.

The chunk affects downstream control flow indirectly. Any generated implementation of `iswalpha`-like Unicode classification, identifier lexing, or C++ library Unicode tests may branch on membership in these ranges.

## State And Data Effects

- The chunk has no mutable state and performs no I/O by itself.
- Its state is the ordered set of Unicode scalar intervals assigned to derived properties.
- Section totals are integrity checks for full sections. The three complete sections in this chunk provide totals that consumers can validate: `ID_Start` 141,269, `ID_Continue` 144,541, and `XID_Start` 141,246.
- The leading `# Total code points: 2981` is not a total for data in this chunk; it closes the previous `Changes_When_Casemapped` property.
- The `XID_Continue` state is incomplete in this chunk. The visible records cover early code point ranges only and cannot be used alone as the complete `XID_Continue` set.

## Dependencies

- This file depends on Unicode Standard Annex #31 for identifier property semantics and Unicode Standard Annex #15 for normalization-closure behavior of the `XID_*` properties.
- The `ID_Start` and `ID_Continue` definitions depend conceptually on general categories (`Lu`, `Ll`, `Lt`, `Lm`, `Lo`, `Nl`, `Mn`, `Mc`, `Nd`, `Pc`) plus `Other_ID_Start`, `Other_ID_Continue`, `Pattern_Syntax`, and `Pattern_White_Space`.
- Consumers must understand the Unicode data-file syntax used by UCD files: comments beginning with `#`, semicolon-separated fields, inclusive hexadecimal ranges, and optional comment annotations.
- In this repository, the path under `libcxx/utils/data/unicode/` suggests the file is input data for libc++ Unicode-related generation, validation, or tests rather than hand-authored library logic.

## Risks And Invariants

- Range fidelity is the main invariant. Off-by-one errors in inclusive ranges can admit or reject identifier characters incorrectly.
- Section totals are useful only for complete sections. Applying the `XID_Continue` total check to this chunk would be invalid because the section continues after line 9378.
- The same code point may legitimately appear in multiple sections because these properties are related sets, for example `ID_Start` code points also appearing in `ID_Continue`.
- `ID_Continue` contains characters not valid for identifier starts, including digits, connector punctuation, combining marks, spacing marks, and selected punctuation. Consumers must not collapse `ID_Start` and `ID_Continue`.
- `XID_Start` and `XID_Continue` are not simple aliases for `ID_Start` and `ID_Continue`; they carry normalization-closure adjustments. Implementations using normalized identifiers should prefer the `XID_*` sets when required by their language specification.
- The `# NOTE` text contains a visible typo, `isIdentifer`, in both `XID_*` descriptions. This is data-file commentary, but exact-text tests or parsers should not depend on corrected spelling.
- Manual edits are risky because this is generated Unicode data. Changes should normally come from updating the Unicode data source version and regenerating dependent artifacts.

## Unresolved Cross-Chunk References

- Lines before 6187 contain the full header and earlier derived-property sections, including the `Changes_When_Casemapped` records whose total is reported at line 6188.
- Lines after 9378 contain the remainder of `XID_Continue`, its section total, and later derived properties in the same source file.
- Any generator or test harness that consumes this file is outside the chunk; this report only observes the source data format and visible property definitions.
- The authoritative definitions for `Other_ID_Start`, `Other_ID_Continue`, `Pattern_Syntax`, `Pattern_White_Space`, and general categories are not defined in this chunk and must come from other UCD files or generated data.


### chunk_00ba4b68a0da_0004 lines 9379-12530

# Chunk Research: chunk_00ba4b68a0da_0004

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`
Line range: 9379-12530

## Scope

This chunk is a middle slice of the Unicode 16.0.0 `DerivedCoreProperties.txt` data file vendored under libc++'s Unicode generation inputs. The visible range starts inside the `XID_Continue` derived property at Tamil vowel-sign rows and ends inside the `Grapheme_Base` derived property at Marchen letters.

The chunk is data-only Unicode Character Database content. It contains no executable code, functions, classes, or direct build rules. Its API surface is the semicolon-delimited property rows consumed by libc++ Python table generators and by any validation tooling that parses Unicode property files.

## APIs And Data Defined

- Each data row has the UCD shape `codepoint-or-range ; property # category/count/name`, for example `0BBE..0BBF ; XID_Continue # Mc [2] ...`.
- The visible chunk contains 3,108 property rows.
- Visible property row counts are: 1,180 `XID_Continue` rows, 27 `Default_Ignorable_Code_Point` rows, 411 `Grapheme_Extend` rows, and 1,490 `Grapheme_Base` rows.
- Count annotations in the visible rows sum to 142,061 `XID_Continue` code points, 4,174 `Default_Ignorable_Code_Point` code points, 2,193 `Grapheme_Extend` code points, and 58,890 visible `Grapheme_Base` code points.
- `XID_Continue` in this chunk covers continuation characters from Tamil dependent signs through supplementary-plane identifier characters, including South Asian scripts, Hangul, CJK ideographs, variation selectors, mathematical letters, and many historic scripts. The full property begins before this chunk and its section total is visible at line 10560.
- `Default_Ignorable_Code_Point` is complete within this chunk: its heading starts at line 10564, rows run from line 10583 through 10609, and the section total is at line 10611.
- `Grapheme_Extend` is complete within this chunk: its heading starts at line 10615, rows run from line 10620 through 11030, and the section total is at line 11032.
- `Grapheme_Base` starts at line 11036 and continues beyond this chunk. The visible rows cover ASCII and Latin through many BMP scripts and later supplementary scripts up to `11C72..11C8F ; Grapheme_Base`, but the remaining base ranges are outside the requested range.

## Control Flow

There is no runtime control flow in this file. Control flow exists in consuming tools:

1. A libc++ Unicode generation script opens `utils/data/unicode/DerivedCoreProperties.txt`.
2. It parses non-comment property rows into lower bound, upper bound, and property name records.
3. It filters or compacts records for a target table, such as grapheme segmentation or escaped-output support.
4. Generated C++ headers use compact lookup tables at libc++ runtime.

For this chunk, the most direct consumer is grapheme and format support. `Grapheme_Extend` rows drive whether a code point is treated as an extending grapheme property. `Default_Ignorable_Code_Point` and `XID_Continue` are visible as data in the same file and may be consumed by generic parsers, but this chunk alone does not show a libc++ runtime API using every property present here.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its property rows are source-of-truth input state for generated libc++ Unicode tables.
- The section totals act as integrity state for the property blocks. `XID_Continue`, `Default_Ignorable_Code_Point`, and `Grapheme_Extend` totals are visible here; the `Grapheme_Base` total is outside this chunk.
- The property derivation comments are semantically relevant state. `Default_Ignorable_Code_Point` is documented here as derived from default-ignorable, format, and variation-selector sources with exclusions, and its comment notes interactions with `XID_Continue` and `NFKC_CF` stability.
- `Grapheme_Extend` is documented as generated from `Me + Mn + Other_Grapheme_Extend`.
- `Grapheme_Base` is documented as the complement of control, format, surrogate, private-use, unassigned, line/paragraph separators, and `Grapheme_Extend`, with an explicit caveat about private-use interpretation.

## Dependencies

- The file header identifies this as `DerivedCoreProperties-16.0.0.txt`, dated 2024-05-31, from the Unicode Character Database.
- `sources/llvm-project/libcxx/utils/data/unicode/README.txt` records this file as sourced from Unicode's latest UCD `DerivedCoreProperties.txt`.
- `sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_table.py` documents `DerivedCoreProperties.txt` as one of the Unicode data inputs for generating format-related grapheme data.
- `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` opens this file directly as `derived_core_path` and parses property lines into compact ranges.
- `sources/llvm-project/libcxx/include/__format/write_escaped.h` consumes generated grapheme-property tables when deciding whether a `Grapheme_Extend=Yes` code point must be escaped after an escaped predecessor.
- The data format depends on UAX #44 conventions: hexadecimal scalar ranges, property names after `;`, comments after `#`, general-category abbreviations, and optional bracketed range counts.

## Risks And Invariants

- Exact Unicode version alignment is an invariant. Regenerating from a different UCD version can change row ranges, code point totals, and generated libc++ tests.
- Parsers must ignore comments and blank lines while preserving the property name and range fields. Treating the general category in the comment as the property would corrupt generated tables.
- This chunk starts inside `XID_Continue`, so chunk-local analysis cannot validate the full `XID_Continue` row set or its total without previous lines.
- This chunk ends inside `Grapheme_Base`, so chunk-local analysis cannot validate the full `Grapheme_Base` row set or its total without following lines.
- `Default_Ignorable_Code_Point` includes reserved ranges such as `2065`, `FFF0..FFF8`, `E0000`, `E0002..E001F`, `E0080..E00FF`, and `E01F0..E0FFF`. Consumers must support unassigned code point ranges, not only named characters.
- Large ranges such as CJK ideograph blocks and variation-selector blocks can dominate counts. Any generator using fixed-width packing or offset compaction must preserve upper-plane values such as `E0100..E01EF`.
- Some code points appear in multiple properties across the file. For example variation selectors are both default-ignorable and grapheme-extending. Consumers must apply property-specific semantics instead of assuming disjoint sets.
- The comment for `Default_Ignorable_Code_Point` explicitly warns that DICP changes can affect `XID_Continue` and normalization case folding stability, so manual edits are high risk.

## Unresolved Cross-Chunk References

- Lines before 9379 contain the beginning of `XID_Continue`, including its derivation comments and earlier code point ranges.
- Lines after 12530 contain the rest of `Grapheme_Base`, including later Marchen rows, Masaram Gondi, CJK, emoji/symbol blocks, and the section total.
- Other derived properties in the same file, such as earlier identifier or math properties and later sections after `Grapheme_Base`, are outside this chunk.
- The generated C++ tables produced from this data are outside the chunk; this report can identify likely consumers but cannot prove generated output deltas without running the generation scripts.
- The upstream Unicode derivation inputs named in comments, including `Other_Default_Ignorable_Code_Point`, `Variation_Selector`, general categories, `Other_Grapheme_Extend`, and private-use policy decisions, are not included in this file chunk.


### chunk_8881dec74f5a_0005 lines 12531-13362

# Chunk Research: chunk_8881dec74f5a_0005

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`
Line range: 12531-13362

## Scope

This chunk is a Unicode Character Database data slice, not executable source. It contains property-range records and section metadata from the tail of `DerivedCoreProperties.txt`.

The requested range starts in the middle of the `Grapheme_Base` section at `11CA9 ; Grapheme_Base` and runs through the physical end of the file. Within the range, the visible records are:

- 283 `Grapheme_Base` range lines, from Marchen combining spacing marks through high CJK unified ideograph ranges.
- The full visible `Grapheme_Link (deprecated)` section, 64 range lines representing 69 code points.
- The `Indic_Conjunct_Break` section preamble, including the `@missing` rule that all unlisted code points have `InCB; None`.
- The complete visible `InCB; Linker` subsection, 6 code points.
- The complete visible `InCB; Consonant` subsection, 26 range lines representing 240 code points.
- The complete visible `InCB; Extend` subsection, 407 range lines representing 2192 code points, followed by `# EOF`.

## APIs And Data Defined

There are no functions, classes, macros, declarations, or runtime APIs. The data API is the stable UCD text format:

- Code point or range in uppercase hex, for example `11CA9` or `20000..2A6DF`.
- Semicolon-separated property name, for example `Grapheme_Base`, `Grapheme_Link`, or `InCB; Extend`.
- Comment payload after `#` containing general category, optional range count, and character-name span.
- Section comments and total-code-point comments that delimit derived properties.

The `InCB` records are the most directly visible libc++ input API in this chunk. `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` matches only lines shaped like `hex[..hex] ; InCB; <prop>` and extracts `lower`, `upper`, and `prop`. In this chunk, that yields the `Linker`, `Consonant`, and `Extend` values used to generate libc++'s Indic conjunct break lookup table.

The `Grapheme_Base` and `Grapheme_Link` records are data definitions in the UCD file, but the visible libc++ Indic generator ignores them because its regex requires `InCB;`. Other Unicode tooling could parse these sections by property name.

## Control Flow

The file has no direct control flow. Control flow is imposed by consumers that stream over the text line by line:

1. Ignore blank lines and comments unless section metadata is needed.
2. Match property records by semicolon-delimited property fields.
3. Convert single code points and `lower..upper` ranges from hex to integers.
4. Assign the parsed property to each range, optionally compacting adjacent ranges with the same property.
5. Apply section-level defaults such as `# @missing: 0000..10FFFF; InCB; None`.

For `generate_indic_conjunct_break_table.py`, the effective control flow is even narrower: every line in this chunk before line 12906 is ignored except as comments/text, then all `InCB; Linker`, `InCB; Consonant`, and `InCB; Extend` records are parsed until EOF. The generator later compacts ranges and emits a binary-search table for C++ formatting internals.

## State And Data Effects

This chunk does not mutate repository state or program state at runtime. Its state is declarative Unicode classification data.

The visible `Grapheme_Base` tail marks spacing marks, letters, digits, punctuation, symbols, numbers, and large ideograph blocks as base characters for grapheme handling. The high-volume state is dominated by CJK ranges, including `20000..2A6DF`, `2A700..2B739`, `2B820..2CEA1`, `2CEB0..2EBE0`, `30000..3134A`, and `31350..323AF`.

The `Grapheme_Link` section is explicitly deprecated and generated from `Canonical_Combining_Class=Virama`; comments instruct consumers to use canonical combining class directly instead. Its records still classify virama/linking marks across Indic and related scripts.

The `Indic_Conjunct_Break` state defines three explicit non-`None` values in this chunk:

- `Linker`: six virama code points for Devanagari, Bengali, Gujarati, Oriya, Telugu, and Malayalam.
- `Consonant`: consonant ranges for Devanagari, Bengali, Gujarati, Oriya, Telugu, and Malayalam.
- `Extend`: combining marks, spacing marks, enclosing marks, joiners, variation selectors, emoji modifiers, tags, and script-specific marks from `0300..036F` through `E0100..E01EF`.

All other code points inherit `InCB; None` from the visible `@missing` rule.

## Dependencies

- The data format is the Unicode Character Database `DerivedCoreProperties.txt` format. Section names, totals, range syntax, and comments are upstream data conventions.
- `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` depends on this file for `InCB` data and recognizes only `InCB` records using its line regex.
- The generated table emitted by that script depends on `<__algorithm/upper_bound.h>`, `<__config>`, `<__cstddef/ptrdiff_t.h>`, `<__iterator/access.h>`, and `<cstdint>` in its C++ output, but those are generated-consumer dependencies rather than dependencies of this text chunk.
- The `Indic_Conjunct_Break` comments reference UAX #44 derivation from `Grapheme_Cluster_Break`, `Indic_Syllabic_Category`, `Canonical_Combining_Class`, and `Script` properties.
- Neighboring chunks contain the earlier `Grapheme_Base` section header and the earlier `Grapheme_Base` ranges from lower code points through `11C72..11C8F`.

## Risks And Invariants

- Section boundaries are significant. This chunk starts inside `Grapheme_Base`; a chunk-local parser that assumes the first property header is present would misclassify or drop lines 12531-12815.
- `Grapheme_Link` is deprecated. New consumers should not treat it as the authoritative conjunct-linking property when the file itself says to use canonical combining class directly.
- `InCB` parsing must distinguish `InCB; Linker`, `InCB; Consonant`, and `InCB; Extend` from ordinary derived properties. Splitting only on the first semicolon would lose the second-level `InCB` value.
- The `@missing` rule is essential for lookup correctness: absence from the explicit `InCB` records means `None`, not an unknown value or parse failure.
- The visible generated totals are useful integrity checks: `Grapheme_Base` total is 152730 for the whole section, `Grapheme_Link` total is 69, `InCB; Linker` total is 6, `InCB; Consonant` total is 240, and `InCB; Extend` total is 2192.
- Some ranges are large enough to exceed compact table encodings that store range size in small bit fields. The local Indic generator comments note a 512-element range-size limit and split larger generated entries; this matters for `InCB; Extend` ranges such as tag and variation-selector blocks if table encoding changes.
- Comments include character names and category/count annotations but should not be the source of truth for range bounds. Consumers should parse the pre-comment fields.

## Unresolved Cross-Chunk References

- The start of the `Grapheme_Base` section, including its header and earlier ranges, is outside this chunk. The chunk-local first line `11CA9 ; Grapheme_Base` has no visible section declaration.
- The derivation inputs named in the `Indic_Conjunct_Break` comments, especially Grapheme Cluster Break, Indic Syllabic Category, Canonical Combining Class, and Script data, are not present in this file slice.
- The code that consumes `Grapheme_Base` and `Grapheme_Link` properties, if any in this repository, is not visible in this chunk. Only the `InCB` generator dependency is directly identifiable from local searches.
- The generated output table produced from these `InCB` records is outside this data file; validating the final C++ lookup requires inspecting the generated header and tests in other chunks/files.

