# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_report_decorator.h

## Purpose
This header defines the common color/style tag provider used when rendering sanitizer reports. It abstracts whether ANSI color escapes should be emitted while keeping formatting decisions centralized.

## Important APIs/Data Structures
The main type is `SanitizerCommonDecorator`, which exposes `Bold`, `Default`, `Warning`, `Error`, `MemoryByte`, and protected color helpers such as `Red`, `Yellow`, and `Cyan`. The only stored state is `ansi_`, initialized from `ColorizeReports()`.

## Control Flow
Construction snapshots whether report colorization is enabled. Every accessor returns either an ANSI escape sequence or an empty string, so callers can embed formatting tags unconditionally in report templates.

## Dependencies
It depends on `sanitizer_common.h` for `ColorizeReports()` and common runtime declarations. No allocator or OS-specific logic is involved.

## Integration Points
Report printers in higher-level sanitizers can subclass or instantiate this decorator to keep color policy consistent. The dedicated `Warning`, `Error`, and `MemoryByte` aliases give semantic naming rather than raw color choices.

## Risks
The file itself notes that the ANSI strategy is not portable, especially on Windows where console coloring is handled differently. Because accessors return raw escape codes, callers must ensure output streams can tolerate them.

## Test/Build Signals
Being header-only, validation is mostly visual: colored reports should appear when `ColorizeReports()` is enabled and degrade to plain text otherwise. Cross-platform builds should verify that Windows code paths do not rely on these ANSI strings.
