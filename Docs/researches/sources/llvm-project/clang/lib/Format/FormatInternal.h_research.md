# Research: sources/llvm-project/clang/lib/Format/FormatInternal.h

Source group: `group-004909-8603d936dfa5`
Grouped report: `Docs/researches/groups/group-004909-8603d936dfa5_research.md`

## `sources/llvm-project/clang/lib/Format/FormatInternal.h`
Purpose: declares the internal overload of `reformat` that formats embedded fragments with caller-supplied surrounding-column context.

- Important symbols/configuration:
  - `internal::reformat(const FormatStyle&, StringRef Code, ArrayRef<tooling::Range>, unsigned FirstStartColumn, unsigned NextStartColumn, unsigned LastStartColumn, StringRef FileName, FormattingAttemptStatus *Status)`.
  - The header comment explains the contract for fragment formatting inside surrounding code, especially raw-string-like embedded content:
    - `FirstStartColumn`: where fragment starts.
    - `NextStartColumn`: indentation imposed on subsequent fragment lines.
    - `LastStartColumn`: ending column to use when the last line is empty.

- Dependencies/integration role:
  - Includes only public-facing formatting/tooling types (`FormatStyle`, `tooling::Replacements`, `FormattingAttemptStatus`) and exposes an internal hook used by implementation files that need richer context than the public `reformat` wrapper.
  - Serves as the ABI boundary inside the formatting library between public simple entry points and context-aware fragment formatting.

- Risks:
  - Column-context semantics are easy to misuse; incorrect `First/Next/LastStartColumn` values will mis-indent embedded fragments even if core formatting logic is correct.
  - The interface assumes callers understand range extension and fragment-surroundings interaction; this is not a generic text-formatting API.

- Study notes:
  - Pair this header with `internal::reformat` in `Format.cpp`; the header comment is the clearest explanation of why the extra column parameters exist.
  - Useful when tracing formatting of raw strings or nested source snippets, not just whole-file formatting.
