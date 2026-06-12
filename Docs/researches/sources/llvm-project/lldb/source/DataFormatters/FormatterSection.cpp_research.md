# Research: sources/llvm-project/lldb/source/DataFormatters/FormatterSection.cpp

## Purpose

`FormatterSection.cpp` loads formatter definitions embedded in object-file sections. It parses LLDB type-summary and formatter bytecode records from modules and installs summaries or synthetic children into the default data-visualization category.

## Important APIs and Data Structures

- `ForEachFormatterInModule()` locates a `SectionType`, extracts section bytes, iterates padded records, validates version 1 records, and passes each type name plus record payload to a callback.
- `LoadTypeSummariesForModule()` parses string summary payloads from `eSectionTypeLLDBTypeSummaries`.
- `LoadFormattersForModule()` parses flags and bytecode methods from `eSectionTypeLLDBFormatters`.
- `CreateSyntheticImpl()` maps signature-indexed `MemoryBuffer` methods into `BytecodeSyntheticChildren::SyntheticBytecodeImplementation`.
- Type names beginning with `^` are treated as regex formatter matches.

## Control Flow

The common record iterator skips zero padding, decodes version and record size as ULEB values, creates a bounded extractor for version 1 records, decodes a length-prefixed type identifier, and invokes the callback on the remaining payload. Type-summary loading then decodes a length-prefixed summary string, validates non-empty type and summary strings, creates a `StringSummaryFormat`, and adds it to the default category.

Formatter loading decodes formatter flags, then loops signature/program pairs. Summary bytecode is stored separately; supported synthetic method signatures are stored by signature index. If a summary program exists, it creates `BytecodeSummaryFormat`; otherwise it creates `BytecodeSyntheticChildren` with the collected methods.

## Dependencies

The file depends on `Module`, `SectionList`, section data extraction, `DataVisualization`, `TypeCategoryImpl`, `FormatterBytecode`, `TypeSynthetic`, `StringSummaryFormat`, `BytecodeSummaryFormat`, `BytecodeSyntheticChildren`, `MemoryBuffer`, and LLDB logging.

## Integration Points

Module loading can call these functions to make embedded formatter metadata available to normal data formatter lookup. The installed entries go into the global default category exposed by `DataVisualization`.

## Risks

Malformed ULEB lengths or record sizes can desynchronize parsing; cursor errors are logged but later records may be skipped. Unsupported versions are skipped. `LoadFormattersForModule()` assumes `type_name.front()` is valid, so empty type names in formatter sections are risky. The signature comparison uses enum ordering to decide supported synthetic methods, so enum changes must preserve expectations. Embedded formatters mutate global default category state.

## Test/Build Signals

Build signals include section type enums and bytecode formatter classes compiling. Runtime signals include loading summaries from `eSectionTypeLLDBTypeSummaries`, loading bytecode summaries and synthetics from `eSectionTypeLLDBFormatters`, regex and exact matches, unsupported-version logging, malformed-record logging, and subsequent value-object display using installed formatters.
