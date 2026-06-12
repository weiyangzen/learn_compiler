# Research: sources/llvm-project/lldb/examples/summaries/cocoa/CFString.py

## Purpose

`CFString.py` is an LLDB formatter for `NSString`, `CFStringRef`, `CFMutableStringRef`, and `NSAttributedString`. It attempts to summarize string contents by reading CoreFoundation string internals directly, with expression-evaluation fallbacks.

## Important APIs and Data Structures

- `CFString_SummaryProvider()` returns Objective-C-style `@"..."` string summaries.
- `CFAttributedString_SummaryProvider()` reads the embedded string pointer from an attributed string.
- `CFStringSynthProvider` computes flags and exposes synthetic children for debugging (`mutable`, `inline`, `explicit`, `unicode`, `special`, `content`).
- Content handlers include `handle_unicode_string`, `handle_unicode_string_safe`, `handle_inline_explicit`, `handle_mutable_string`, `handle_UTF8_inline`, `handle_UTF8_not_inline`, and `handle_special`.
- Flag helpers decode `CFRuntimeBase` info bits.

## Control Flow

The summary provider creates a `CFStringSynthProvider`, asks for the `content` child, and converts it to a summary string. The synth provider reads pointer size/endian, reads the info byte from `CFRuntimeBase`, computes mutability/inline/explicit/unicode/special flags, and then chooses a content handler. Unicode paths read process memory two bytes at a time until a null terminator or limit. UTF-8 paths return `SBValue` pointers into inline or external storage.

## Dependencies

The file depends on LLDB Python APIs, Objective-C runtime helpers, and logger support. It uses `SBProcess.ReadMemory`, `SBError`, `SBValue.CreateValueFromExpression`, `CreateValueFromAddress`, `CreateChildAtOffset`, byte-order constants, and target address size.

## Integration Points

`__lldb_init_module()` registers summaries for NSString/CoreFoundation string types and NSAttributedString. Other formatter files import and call `CFString.CFString_SummaryProvider` for fields that are strings, such as exceptions, notifications, and time zones.

## Risks

The formatter relies on fragile CFString private flags and offsets. Some paths build expressions from Python byte strings, which can be problematic with quotes, non-ASCII, or Python 3 bytes representation. The safe fallback runs target Objective-C code. `read_unicode` assumes readable memory and a null terminator within 2048 code units.

## Test/Build Signals

Signals include correct summaries for inline UTF-8, external UTF-8, mutable, Unicode, special-case, and attributed strings; correct behavior on 32-bit versus 64-bit and endian variants; no Python exceptions for invalid pointers; and working consumers such as `NSException.py` and `NSNotification.py`.
