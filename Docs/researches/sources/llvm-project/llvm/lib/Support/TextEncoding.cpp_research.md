# Research: sources/llvm-project/llvm/lib/Support/TextEncoding.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/TextEncoding.cpp`
- Encoding conversion abstraction with a built-in table path for UTF-8 <-> IBM1047 and optional ICU or iconv backends for general named encodings.
- Key configuration is `HAVE_ICU`, `HAVE_WINDOWS_ICU`, and `HAVE_ICONV`; `normalizeCharSetName` and `getKnownEncoding` canonicalize aliases, and concrete implementations are `TextEncodingConverterTable`, `TextEncodingConverterICU`, and `TextEncodingConverterIconv`.
- Risks/study notes: buffer overflow handling grows the destination and restarts conversion from the beginning, so large incremental conversions can repeat work; backend error mapping is intentionally coarse and unsupported builds return `invalid_argument`.
