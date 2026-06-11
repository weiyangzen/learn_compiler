# Research: sources/llvm-project/llvm/include/llvm/Support/FormatVariadicDetails.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/FormatVariadicDetails.h`
- Purpose: internal adapter-selection machinery for `formatv`.
- Important symbols: abstract `support::detail::format_adapter`, `provider_format_adapter`, `stream_operator_format_adapter`, trait checks `has_FormatProvider`, `has_StreamOperator`, `uses_format_member`, `uses_format_provider`, `uses_stream_operator`, `uses_missing_provider`, and `build_format_adapter`.
- Dependencies/integration: depends on `raw_ostream` and LLVM detection traits; this is the dispatch layer behind the documented formatter search order.
- Risks/study notes: priority is fixed as member-adapter, then `format_provider`, then `operator<<`; there is a deliberate static assertion forbidding `llvm::Error` by value unless wrapped in `fmt_consume()`.
