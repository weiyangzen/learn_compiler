# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSException.py

## Purpose

`NSException.py` is an LLDB summary formatter for `NSException`. It displays the exception name and reason.

## Important APIs and Data Structures

- `NSKnownException_SummaryProvider` reads `name` and `reason` object pointers from known `NSException` layout.
- `NSUnknownException_SummaryProvider` falls back to evaluating `[exception name]` and `[exception reason]`.
- `GetSummary_Impl()` selects a provider using Objective-C runtime class detection.
- `NSException_SummaryProvider()` handles runtime special situations and formats the final description.
- The file reuses `CFString.CFString_SummaryProvider` to summarize name/reason strings.

## Control Flow

Known exceptions cache Objective-C `id`, read name at one pointer past isa and reason at two pointers past isa, then pass both values to the CFString formatter. Unknown exceptions build expression paths and evaluate Objective-C accessors. The public summary provider catches failures and returns a generic exception error string when needed.

## Dependencies

The script depends on `lldb.runtime.objc.objc_runtime`, formatter metrics, `CFString`, `lldb`, and formatter logging. It uses `SBStream`, `CreateChildAtOffset`, and `CreateValueFromExpression`.

## Integration Points

`__lldb_init_module()` registers the formatter for `NSException`. It integrates with `CFString.py` for string rendering and with the shared Objective-C runtime detection wrappers.

## Risks

The direct offsets assume private NSException field order. Subclasses or runtime changes may require fallback. Expression fallback runs target code. If `CFString_SummaryProvider` fails, this formatter propagates poor name/reason text.

## Test/Build Signals

Signals include summaries containing both name and reason for standard exceptions, expression fallback for subclasses, clean runtime wrapper messages for invalid objects, and successful registration through `type summary add`.
