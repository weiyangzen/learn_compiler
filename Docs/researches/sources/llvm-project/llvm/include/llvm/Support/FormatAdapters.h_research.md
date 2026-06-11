# Research: sources/llvm-project/llvm/include/llvm/Support/FormatAdapters.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/FormatAdapters.h`
- Purpose: formatv adapters that post-process already-formattable items with alignment, padding, repetition, or explicit `Error` consumption.
- Important symbols: `FormatAdapter<T>`, `AlignAdapter`, `PadAdapter`, `RepeatAdapter`, `ErrorAdapter`, and helper factories `fmt_align`, `fmt_pad`, `fmt_repeat`, `fmt_consume`.
- Dependencies/integration: sits on top of `FormatCommon`, `FormatVariadicDetails`, `Error.h`, and `raw_ostream`; this is part of the higher-level `formatv` ecosystem.
- Risks/study notes: `ErrorAdapter` consumes the wrapped `Error` in its destructor, matching LLVM’s checked-error rules; use `fmt_consume(std::move(E))` when formatting an `Error` by value.
